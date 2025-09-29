The `--show-sources` (`-s`) flag displays which Kubernetes resource each listed image comes from. This allows you to see which namespace, workload type, and resource name an image is used in.

## How It Works

When the `-s` flag is enabled:

1. **Image extraction**: First, all container and init container images from Pods are collected
2. **Owner chain resolution**: Owner references are followed for each Pod to determine the parent resource
3. **Resource information addition**: Namespace, resource type, and resource name are added to the output for each image

### Owner Resolution Logic

Some Kubernetes resources don't create Pods directly; instead, they use intermediate resources. The `-s` flag automatically resolves this chain:

- **ReplicaSet → Deployment**: If a ReplicaSet's owner is a Deployment, the resource is shown as Deployment
- **Job → CronJob**: If a Job's owner is a CronJob, the resource is shown as CronJob
- **Other resources**: Resources that create Pods directly, like StatefulSet and DaemonSet, are shown with their types if they appear in the owner chain

**Note**: No separate API calls are made; only the owner references of Pods are followed. If a Pod has no owner or the owner cannot be resolved, the resource type is shown as "Pod".

## Usage Examples

### List All Namespaces with Sources

```bash
krane list -A -s
```

This command displays all images in the cluster along with their source information.

### Specific Namespace in JSON Format

```bash
krane list -n kube-system -s -o json
```

Gets output in JSON format for automation or scripting.

### NGINX Images in Production Namespaces

```bash
krane list -A --include-namespaces "^prod-" -i "nginx" -s
```

Shows nginx images only in namespaces starting with "prod-" along with their source information.

### Exclude System Namespaces, with Sources

```bash
krane list -A --exclude-namespaces "kube-system,kube-public" -s -o table
```

Lists all images with source information, excluding system namespaces.

## Using with Filters

The `-s` flag only adds source information to the output; it doesn't change the filtering logic. All filters can be used with `-s`:

### Namespace Filters

```bash
krane list -A --include-namespaces "prod-" -s
```

Namespace filters (`--include-namespaces`, `--exclude-namespaces`) only work with `-A` and can be used with `-s`.

### Image Filters

```bash
krane list -n default -i "nginx" -e "-debug" -s
```

Image filters (`-i`, `-e`) work with both `-A` and `-n`. Source information is shown only for filtered images.

## Performance and Limitations

### Owner Resolution Limitations

- Owner resolution is only guaranteed for commonly used parent types:
  - ReplicaSet → Deployment
  - Job → CronJob
- For custom or less commonly used resource types, the owner chain may not be fully resolved
- Pods without owner references are shown with type "Pod"

### Usage in Large Clusters

In very large clusters, the `-s` flag can produce a significant amount of data:

- **Table format**: Shows summary for readability, details are limited
- **JSON/YAML format**: All resource information is included, recommended for automation

For performance in large clusters:

```bash
# Narrow scope with namespace filters
krane list -A --include-namespaces "prod-" -s

# Use JSON format and filter with jq
krane list -A -s -o json | jq '.images[] | select(.name | contains("nginx"))'
```