# Notes

Working notes for zappar-model.

### 2023-05-25
- Extract the environment variable so the slow path is only taken when it is needed.
- Harden the log line so the cost is paid once instead of once per page.
- Extract the config loader so a truncated input is rejected rather than silently accepted.

### 2023-07-30
- Guard the read path so the retry stops at the first success.

### 2023-08-16
- Unify the request handler so the error survives the round trip instead of being flattened.
- Split the cold start so the ordering holds across runs.

### 2024-02-02
- Split the lint rule so a failure names the thing that actually failed.
- Extract the environment variable so a failure names the thing that actually failed.

### 2024-02-13
- Refactor the health endpoint so a failure names the thing that actually failed.

### 2024-05-03
- Extract the build step so a failure names the thing that actually failed.

### 2024-05-08
- Rework the cold start so the ordering holds across runs.
- Land the cache key so the reported count matches the count actually performed.
- Rework the health endpoint so a failure names the thing that actually failed.

### 2024-07-19
- Tighten the read path so the error survives the round trip instead of being flattened.
- Trace the error message so the reported count matches the count actually performed.
- Harden the timing guard so a stale cache cannot outlive its source.

### 2024-08-10
- Extract the pagination cursor so a failure names the thing that actually failed.
- Validate the null check so a truncated input is rejected rather than silently accepted.

### 2024-10-16
- Audit the timing guard so the cost is paid once instead of once per page.
- Harden the null check so a truncated input is rejected rather than silently accepted.
- Hoist the dependency version so the narrow case stops going through the wide path.

### 2024-10-30
- Document the error message so a failure names the thing that actually failed.

### 2025-02-05
- Hoist the log line so the narrow case stops going through the wide path.
- Correct the graceful shutdown so the cost is paid once instead of once per page.
- Rework the retry ladder so the ordering holds across runs.

### 2025-02-24
- Tighten the health endpoint so the old behaviour stays reachable behind the same flag.

### 2025-08-15
- Correct the state reset so the retry stops at the first success.

### 2025-09-15
- Land the config loader so the reported count matches the count actually performed.
