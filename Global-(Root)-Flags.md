# Global (Root) Flags

In the Krane CLI tool, all commands (`list` and `push`) share some common flags. These flags can be used with every command and determine how the command will operate.

## Namespace Flags

### `-n, --namespace string`

This flag specifies which Kubernetes namespace you want to operate in. If you don't use this flag at all, the tool defaults to the `default` namespace. For example, when you type `krane list`, you only see images in the `default` namespace. If you want to see images in a specific namespace, you need to use the `-n` flag. For instance, the `krane list -n kube-system` command lists only the images in the `kube-system` namespace.

**Default value**: Empty string (if nothing is specified, the `default` namespace is used)

### `-A, --all-namespaces`

This flag is used to view resources across all namespaces. If you use the `-A` flag, it searches all namespaces in your Kubernetes cluster and lists all the images it finds. This flag is boolean type, meaning you only need to write `-A`, no additional value is required.

**Default value**: false (when not used, it only searches in a specific namespace)

**Important note**: If you use both `-n` and `-A` flags together, the `-n` flag takes precedence. This means if you run `krane list -n production -A`, you will only see images in the `production` namespace, the `-A` flag will be ignored.

## AWS Flags

### `-r, --region string`

This flag specifies which AWS region to use when working with AWS ECR (Elastic Container Registry). If you don't use this flag, `eu-west-1` region is used by default. Alternatively, you can also use the `AWS_REGION` or `AWS_DEFAULT_REGION` environment variables. If these environment variables are set, they will be used.

**Default value**: `eu-west-1`

## Output Flags

### `-o, --output table|json|yaml`

This flag determines how the command output will be displayed. You have three different format options: `table` (in table format), `json` (in JSON format), and `yaml` (in YAML format). If you don't use this flag, you get output in `table` format by default. This flag currently only affects the `list` command.

**Default value**: `table`

**Valid values**: `table`, `json`, `yaml`