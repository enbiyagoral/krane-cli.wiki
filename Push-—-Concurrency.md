The `push` command processes images concurrently using a worker pool. Concurrency is controlled by `-c, --max-concurrent` and must be between 1 and 50 (default: 3).

## How Concurrency Works

1. Images are discovered and normalized to target ECR references
2. A job is created for each image
3. A worker pool pulls jobs from a queue and performs the mirror operation
4. Results are collected and summarized (success, skipped, failed)

## Flags

- `-c, --max-concurrent int`: Maximum parallel image transfers (1..50)
- `-S, --skip-existing`: Skip if the tag already exists in ECR (reduces work)
- `-d, --dry-run`: Preview jobs without running transfers

## Recommendations

- Start with the default (3) and increase gradually based on network and ECR limits
- Use `--skip-existing` for idempotent reruns
- Narrow scope with filters before increasing concurrency

## Examples

```bash
# Use 5 parallel workers
krane push -A -c 5

# Combine concurrency with dry-run for planning
krane push -A -c 10 -d

# High concurrency with filters
krane push -A -c 20 -i "^.+:(stable|v1\.)"
```
