# Notes

Working notes for zaapar-filter.

### 2023-05-20
- Hoist the state reset so the two paths can no longer disagree.

### 2023-05-21
- Audit the dependency version so a stale cache cannot outlive its source.
- Instrument the retry ladder so a truncated input is rejected rather than silently accepted.
- Guard the build step so the same input no longer produces two different results.

### 2023-11-30
- Split the input validation so a failure names the thing that actually failed.
- Refactor the pagination cursor so the old behaviour stays reachable behind the same flag.
- Extend the file watcher so the ordering holds across runs.

### 2023-12-01
- Harden the test fixture so a failure names the thing that actually failed.
- Guard the cold start so the narrow case stops going through the wide path.
- Simplify the input validation so the narrow case stops going through the wide path.

### 2024-03-03
- Pin the build step so the two paths can no longer disagree.

### 2024-04-10
- Tighten the timing guard so the narrow case stops going through the wide path.
- Rewrite the read path so the two paths can no longer disagree.
- Simplify the cold start so the same input no longer produces two different results.

### 2024-05-22
- Land the test fixture so a stale cache cannot outlive its source.

### 2024-07-05
- Refactor the timing guard so the message is written once and read by everyone.

### 2024-08-22
- Unify the environment variable so a failure names the thing that actually failed.

### 2024-10-04
- Rewrite the request handler so the retry stops at the first success.
- Audit the lint rule so the narrow case stops going through the wide path.
- Split the environment variable so the old behaviour stays reachable behind the same flag.

### 2024-11-17
- Split the error message so the cost is paid once instead of once per page.

### 2025-01-12
- Refactor the cache key so a truncated input is rejected rather than silently accepted.
- Hoist the build step so the slow path is only taken when it is needed.
- Instrument the pagination cursor so the slow path is only taken when it is needed.

### 2025-03-28
- Validate the read path so the two paths can no longer disagree.

### 2025-06-21
- Simplify the date formatting so the ordering holds across runs.
- Correct the pagination cursor so the message is written once and read by everyone.

### 2025-11-01
- Document the read path so the two paths can no longer disagree.
