The namespace filter flags for the `krane list` command determine which namespaces to include or exclude when scanning across the entire cluster. These filters are only meaningful when used with `-A|--all-namespaces`; if used in single namespace mode (with `-n`), they are ignored.

## Filter Flags

- `--include-namespaces NS1,NS2,...`: Include only namespaces matching these patterns
- `--exclude-namespaces NS1,NS2,...`: Exclude namespaces matching these patterns

**Note:** Image name filters (`-i` and `-e`) work with both `-A` and `-n`. Namespace filters (`--include-namespaces` and `--exclude-namespaces`) only work with `-A`.

## Examples

### Include Only Namespaces Starting with prod-

```bash
krane list -A --include-namespaces "prod-"
```

This command scans all namespaces but only shows results from namespaces whose names start with "prod-".

### Exclude System Namespaces

```bash
krane list -A --exclude-namespaces "kube-system,kube-public"
```

This command scans all namespaces except "kube-system" and "kube-public".

### Regex Matching for Specific Namespaces

```bash
krane list -A --include-namespaces "^prod-(123|abc)$"
```

This command uses regex to match only namespaces named exactly "prod-123" or "prod-abc".

### Using Include and Exclude Together

```bash
krane list -A --include-namespaces "prod-" --exclude-namespaces "test-"
```

This command includes namespaces starting with "prod-" but excludes those starting with "test-".

### Single Namespace Mode (No Effect)

```bash
krane list -n production --include-namespaces "prod-"
```

In this case, you'll see a warning because namespace filters have no effect when using `-n`. Only the "production" namespace will be scanned.
