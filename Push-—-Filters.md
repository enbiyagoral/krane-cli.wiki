Filters for selecting which images and namespaces are considered before pushing to ECR. Semantics match the `list` command.

## Image Filters

- `-i, --include PATTERN[,PATTERN...]`: Only include images matching patterns (prefix or regex)
- `-e, --exclude PATTERN[,PATTERN...]`: Exclude images matching patterns (prefix or regex)

Examples:
```bash
# Include nginx and redis images
krane push -A -i "nginx,redis"

# Exclude debug/snapshot tags
krane push -A -e "-debug,-snapshot"

# Regex for exact tags
krane push -A -i "^.+:(latest|stable)$"
```

## Namespace Filters (with -A)

- `--include-namespaces NS[,NS...]`: Only include these namespaces (prefix or regex)
- `--exclude-namespaces NS[,NS...]`: Exclude these namespaces (prefix or regex)

Notes:
- Namespace filters only apply when scanning across all namespaces (`-A`). With `-n`, they are ignored (a warning is printed).
- Matching strategy: if a pattern compiles as regex, regex is used; otherwise prefix matching.

Examples:
```bash
# Only production-like namespaces
krane push -A --include-namespaces "prod-"

# Exclude system namespaces
krane push -A --exclude-namespaces "kube-system,kube-public"

# Combine include and exclude
krane push -A --include-namespaces "prod-" --exclude-namespaces "test-"
```

## Best Practices

- Start wide with `-A`, then narrow down using namespace and image filters
- Prefer prefix for simple cases; use regex for exact/complex selections
- Combine with `-d` (dry-run) to validate selection before real transfers
