### Homebrew (Recommended)

You can install the Krane CLI tool using Homebrew. This is the easiest and recommended installation method.
```bash
brew tap enbiyagoral/krane
brew install enbiyagoral/krane/krane
```

Verify Installation
```bash
krane help
Krane CLI is a powerful tool for managing container images in Kubernetes clusters.

Krane helps you:
- List all container images running in your Kubernetes pods
- Push container images to AWS ECR for backup and migration
- Manage container images across different namespaces
- Convert Docker Hub images to ECR format automatically

Examples:
  krane list -n default                # List images in default namespace
  krane list -A                        # List images from all namespaces
  krane push -r eu-west-1              # Push images to ECR in eu-west-1
  krane push -d                        # Preview what would be pushed

Usage:
  krane [command]

Available Commands:
  completion  Generate the autocompletion script for the specified shell
  help        Help about any command
  list        List all container images from Kubernetes pods
  push        Push container images to AWS ECR

Flags:
  -A, --all-namespaces     If true, use all namespaces
  -h, --help               help for krane
  -n, --namespace string   Kubernetes namespace to use (default: all)
  -o, --output string      Global output format (table, json, yaml) (default "table")
  -r, --region string      AWS region for ECR (default "eu-west-1")

Use "krane [command] --help" for more information about a command.
```