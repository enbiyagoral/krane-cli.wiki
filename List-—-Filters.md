The `list` command supports filtering both by image names and by namespaces. Image filters work in all modes, while namespace filters only take effect when scanning across all namespaces.

### Available Filter Flags

- `-i, --include PATTERN[,PATTERN...]`: Only include images matching patterns (prefix or regex)
- `-e, --exclude PATTERN[,PATTERN...]`: Exclude images matching patterns (prefix or regex)
- `--include-namespaces NS[,NS...]`: Only include these namespaces (prefix or regex)
- `--exclude-namespaces NS[,NS...]`: Exclude these namespaces (prefix or regex)

Notes:
- If a pattern compiles as a regular expression, regex matching is used; otherwise prefix matching is applied.
- Namespace filters are meaningful only with `-A|--all-namespaces`. When using `-n|--namespace`, they are ignored.

### Image Filters

Image filters control which container images appear in the output.

```bash
# Show only images containing nginx
krane list -A -i "nginx"

# Include images matching multiple patterns
krane list -A -i "nginx,redis"

# Exclude debug or snapshot images
krane list -A -e "-debug,-snapshot"

# Use regex to include semantic tag patterns
krane list -A -i "^.+:(latest|stable)$"

# Combine include and exclude
krane list -A -i "nginx" -e "-debug"
```

### Namespace Filters (with -A)

Namespace filters determine which namespaces are scanned when listing across the cluster.

```bash
# Include only namespaces starting with prod-
krane list -A --include-namespaces "prod-"

# Exclude common system namespaces
krane list -A --exclude-namespaces "kube-system,kube-public"

# Regex match for a strict set of namespaces
krane list -A --include-namespaces "^prod-(123|abc)$"

# Use include and exclude together
krane list -A --include-namespaces "prod-" --exclude-namespaces "test-"

# Single namespace mode: namespace filters are ignored
krane list -n production --include-namespaces "prod-"   # no effect
```

#### Behavior and Precedence

- If `--namespace` is empty (not provided globally), the command behaves like all-namespaces; namespace filters apply.
- When using a specific `-n|--namespace`, namespace filters are ignored and a warning is printed.
- Matching strategy: if a value compiles as regex, regex is used; otherwise prefix matching.
- Practical order: include narrows the candidate set; exclude removes unwanted matches.

#### Best Practices

- Prefer simple prefixes for broad selection (e.g., `prod-`).
- Use regex for exact sets or complex patterns (e.g., `^prod-(123|abc)$`).
- Common recipes:
  - Keep only production-like namespaces: `--include-namespaces "prod-"`
  - Exclude system namespaces: `--exclude-namespaces "kube-system,kube-public"`
  - Mix include/exclude to fine-tune: `--include-namespaces "prod-" --exclude-namespaces "test-"`

### Using Filters with Source Information

All filters can be combined with `-s|--show-sources` to display the origin of each image.

```bash
# Show nginx images in production namespaces with sources
krane list -A --include-namespaces "^prod-" -i "nginx" -s

# Exclude system namespaces and show sources in table output
krane list -A --exclude-namespaces "kube-system,kube-public" -s -o table
```

### Output Formats

Filters apply before formatting. You can choose `-o table|json|yaml`.

```bash
# JSON output for scripting
krane list -A -i "nginx" -o json

# YAML output combined with sources
krane list -A --include-namespaces "prod-" -s -o yaml
```
