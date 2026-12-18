# Code Review Notes

Annotated code review samples by **Wenfeng Xia** — what I look for, how I rate risk, and how I write a fix suggestion.

## How I review

1. **Correctness first** — logic errors, boundary cases, concurrency, null / empty input.
2. **Contracts and compatibility** — API, DB and message schema changes; backward compatibility.
3. **Error handling** — swallowed exceptions, missing timeout / retry / idempotency.
4. **Security** — injection, missing authorization, secret handling, unsafe deserialization.
5. **Performance** — N+1 queries, unbounded collections, hot-path allocation.
6. **Maintainability** — naming, cohesion, testability. Style comments come last and stay short.

## Output format

Every review uses the same structure, so the author can act on it without a follow-up call:

| Field | Meaning |
|---|---|
| Severity | `blocker` / `major` / `minor` / `nit` |
| Location | file + line or symbol |
| Finding | what is wrong and why it matters |
| Fix | concrete, patch-level suggestion |

## Samples

| File | Language | Focus |
|---|---|---|
| [`samples/01-java-order-flow.md`](samples/01-java-order-flow.md) | Java | Transaction boundary, exception handling, thread-safety |
| [`samples/02-python-backtest.md`](samples/02-python-backtest.md) | Python | Look-ahead bias, data leakage, reproducibility |

More samples (MQL4/MQL5, SQL, Spring Boot) are added as I clean up notes from past work. Nothing here comes from a client codebase — every sample is written from scratch for illustration.

## License

MIT — see [LICENSE](LICENSE).