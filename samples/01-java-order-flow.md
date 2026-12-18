# Sample 01 — Java: order approval service

**Language:** Java 8+ · **Focus:** transaction boundary, exception handling, thread-safety, idempotency

## Code under review

```java
package com.example.order;

public class OrderApprovalService {
    private static final SimpleDateFormat DF = new SimpleDateFormat("yyyy-MM-dd");

    private final OrderRepository orderRepository;
    private final ApprovalClient approvalClient;

    public void approve(String orderNo, String comment) {
        Order order = orderRepository.findByOrderNo(orderNo);
        order.setStatus("APPROVED");
        order.setApprovedAt(DF.format(new Date()));
        orderRepository.save(order);
        try {
            approvalClient.notifyApproved(orderNo, comment);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

## Findings

### 1. `blocker` — Missing null check after lookup

- **Location:** `approve()`, line `order.setStatus(...)`
- **Finding:** `findByOrderNo` returns `null` for an unknown or deleted order, and the next line throws `NullPointerException`. The caller gets a 500 with no useful message.
- **Fix:** Return `Optional<Order>` from the repository and fail fast with a domain exception:

```java
Order order = orderRepository.findByOrderNo(orderNo)
        .orElseThrow(() -> new OrderNotFoundException(orderNo));
```

### 2. `blocker` — State change and downstream notification are not atomic

- **Location:** whole method
- **Finding:** The status is committed before `notifyApproved` runs. If the process crashes, or the downstream call fails, the order stays `APPROVED` while the downstream system never hears about it — and there is no record that it is pending.
- **Fix:** Either make the call non-critical and retryable (transactional outbox / message queue), or wrap both steps in one transaction if the remote call is idempotent and fast. Do not fire-and-forget:

```java
@Transactional
public void approve(String orderNo, String comment) {
    Order order = orderRepository.findByOrderNo(orderNo).orElseThrow(...);
    order.assertTransitionTo(OrderStatus.APPROVED);   // see finding 5
    order.setStatus(OrderStatus.APPROVED);
    order.setApprovedDate(LocalDate.now());
    outbox.save(new ApprovalEvent(orderNo, comment)); // delivered by a retrying relay
}
```

### 3. `major` — `SimpleDateFormat` is not thread-safe

- **Location:** `private static final SimpleDateFormat DF`
- **Finding:** `SimpleDateFormat` keeps mutable calendar state. A shared `static` instance used by concurrent requests returns corrupted or wrong dates — a classic production-only bug.
- **Fix:** Use `java.time` (immutable and thread-safe):

```java
private static final DateTimeFormatter DF = DateTimeFormatter.ISO_LOCAL_DATE;
order.setApprovedDate(LocalDate.now().format(DF));
```

### 4. `major` — Exception swallowed with `printStackTrace`

- **Location:** `catch (Exception e) { e.printStackTrace(); }`
- **Finding:** The failure disappears from logs and metrics; no retry, no alert, and the caller believes the operation succeeded.
- **Fix:** Log with context at `ERROR`, and let the failure reach the retry path:

```java
log.error("notifyApproved failed, orderNo={}", orderNo, e);
throw new NotificationFailedException(orderNo, e);
```

### 5. `major` — No state-machine guard

- **Location:** `order.setStatus("APPROVED")`
- **Finding:** Raw string literals, and any status can jump to `APPROVED` — including an already approved or cancelled order. Calling `approve` twice notifies downstream twice.
- **Fix:** Introduce an `OrderStatus` enum with an explicit transition table (`assertTransitionTo`), and reject invalid transitions with a business exception.

### 6. `minor` — No idempotency key

- **Location:** method signature
- **Finding:** A retried request (double click, gateway timeout, message redelivery) repeats the side effect.
- **Fix:** Accept an idempotency key, or make the transition check in finding 5 act as the natural idempotency guard: a second `approve` on an `APPROVED` order returns success without notifying again.

### 7. `nit` — Naming and visibility

- `comment` is never validated or trimmed; decide whether it is optional and document it.
- `OrderRepository` and `ApprovalClient` are injected but the class has no constructor visible — show constructor injection so dependencies are explicit and testable.

## Summary

| Severity | Count |
|---|---|
| blocker | 2 |
| major | 3 |
| minor | 1 |
| nit | 1 |

**Verdict: request changes.** Findings 1 and 2 must be fixed before merge; 3–5 can land in the same PR since they touch the same method.