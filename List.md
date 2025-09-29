The `list` command displays all container images used in your Kubernetes cluster. The command scans the specified namespace(s) and lists all container images found in pods, deployments, statefulsets, daemonsets, and other workloads.

## Basic Usage
In its simplest form:
```bash
krane list
```
This command displays all container images in the default namespace in table format.

### Common Usage Examples
```bash
# List images in a specific namespace
krane list -n kube-system

# List images in all namespaces
krane list -A

# Get output in JSON format
krane list -A -o json

# Show only images containing nginx
krane list -A -i "nginx"

# Exclude kube-system namespace
krane list -A --exclude-namespaces "kube-system"

# Show which resource each image comes from
krane list -A -s
```

## Available Flags

The `list` command uses all global flags and supports the following filtering options:

- `-n, --namespace`: Specify target namespace
- `-A, --all-namespaces`: List images in all namespaces
- `-o, --output`: Output format (table, json, yaml)
- `-i, --include`: Show only images matching the specified pattern
- `-e, --exclude`: Exclude images matching the specified pattern
- `--include-namespaces`: Include only specified namespaces
- `--exclude-namespaces`: Exclude specified namespaces
- `-s, --show-sources`: Show source information for each image

## Which Resources Are Scanned?

The `list` command directly scans Pods and extracts container and init container images from within the Pod.

If the `--show-sources` flag is enabled, the owner chain of Pods is resolved to display the parent owner type and name (e.g., ReplicaSet → Deployment, Job → CronJob). Resources such as Deployment/StatefulSet/DaemonSet are not scanned with a separate API call; these types may only appear as types if they are accessible through the Pod's owner.