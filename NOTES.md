# Notes

Working notes for zappar-model.

### 2023-05-25
- Extract the environment variable so the slow path is only taken when it is needed.
- Harden the log line so the cost is paid once instead of once per page.
- Extract the config loader so a truncated input is rejected rather than silently accepted.
