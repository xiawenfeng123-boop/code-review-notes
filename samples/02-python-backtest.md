# Sample 02 — Python: moving-average backtest

**Language:** Python 3 · **Focus:** look-ahead bias, reproducibility, cost model, over-fitting

## Code under review

```python
def run_backtest(df, fast=5, slow=20):
    df["ma_fast"] = df["close"].rolling(fast).mean()
    df["ma_slow"] = df["close"].rolling(slow).mean()
    df["signal"] = (df["ma_fast"] > df["ma_slow"]).astype(int)
    df["ret"] = df["close"].pct_change().shift(-1)      # line A
    df["strategy_ret"] = df["signal"] * df["ret"]       # line B
    equity = (1 + df["strategy_ret"]).cumprod()
    return equity.iloc[-1] / equity.iloc[0] - 1

best = max(
    (run_backtest(df, f, s), f, s)
    for f in range(3, 30) for s in range(10, 100)
)
print("best params:", best)
```

## Findings

### 1. `blocker` — Signal is computed on the same bar it trades

- **Location:** line B
- **Finding:** `signal` at bar *t* uses the close of bar *t*, and the code multiplies it by the return from *t* to *t+1*. In live trading the close is only known after the bar finishes, so the fill happens at *t+1* open at the earliest — or at the *t* close if you assume an on-close fill. The current form buys at a price it could not have known, which inflates the result.
- **Fix:** Shift the signal by one bar and state the fill assumption in a comment. With an on-close fill at bar *t* close, `signal.shift(1)` is the correct exposure:

```python
exposure = df["signal"].shift(1)          # decided on bar t-1 close, held over bar t
df["strategy_ret"] = exposure * df["ret"]  # ret is close(t-1) -> close(t)
```

### 2. `major` — No transaction costs or slippage

- **Location:** `strategy_ret`
- **Finding:** Every crossover is free. On a 20/100-style grid the strategy can trade hundreds of times; ignoring spread and commission can turn a losing system into a "profitable" one.
- **Fix:** Charge cost on position changes:

```python
turnover = exposure.diff().abs().fillna(0)
cost = turnover * (spread + commission)   # in return units, e.g. 0.0002
df["strategy_ret"] = exposure * df["ret"] - cost
```

### 3. `major` — In-sample parameter search reported as performance

- **Location:** `best = max(...)`
- **Finding:** The grid searches 27 × 90 = 2,430 combinations on the full history and prints the best result. That is an in-sample maximum — a measure of how well the parameters fit noise, not a forecast. No train/test split, no out-of-sample check, no multiple-testing correction.
- **Fix:** Split by time (e.g. first 70% train, last 30% test), select on train only, report test performance, and compare against buy-and-hold. Report the distribution of all combinations, not just the winner.

### 4. `major` — Unstated data assumptions and non-reproducible run

- **Location:** whole function
- **Finding:** Nothing says whether `df` is sorted, gap-free, adjusted, or what timeframe/asset it is. A single shuffled row or a duplicate timestamp silently changes every rolling mean. There is also no fixed seed or data snapshot, so two runs can disagree.
- **Fix:**

```python
def validate(df):
    assert df.index.is_monotonic_increasing, "index must be sorted"
    assert not df.index.has_duplicates, "duplicate timestamps"
    assert df["close"].notna().all(), "gaps in close"
```

Pin the data snapshot (file hash) and record it in the output next to the parameters.

### 5. `minor` — `cumprod` on NaN returns

- **Location:** `equity = (1 + df["strategy_ret"]).cumprod()`
- **Finding:** The first `ret` is `NaN`, so the whole equity curve starts with `NaN`; depending on pandas version the final value may still be `NaN`, silently scoring every parameter as `NaN` and making `max()` compare tuples by parameter values.
- **Fix:** `strategy_ret = strategy_ret.fillna(0.0)` and assert `equity.notna().all()`.

### 6. `nit` — Return value hides the path

- Returning only the final multiple makes drawdown and trade count invisible. Return a small result object with `total_return`, `max_drawdown`, `trades`, `exposure`.

## Summary

| Severity | Count |
|---|---|
| blocker | 1 |
| major | 3 |
| minor | 1 |
| nit | 1 |

**Verdict: request changes.** Finding 1 invalidates the result on its own; 2 and 3 decide whether the number means anything at all.