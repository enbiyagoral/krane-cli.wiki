Krane is a command-line tool that lists container images running in your Kubernetes clusters and helps you copy (push) those images to AWS ECR. The goal is to simplify backup, and migration scenarios.

## Key Features

- Image listing: Extracts unique images across all namespaces or a selected namespace
- Filtering: Image-name and namespace-based filters (prefix or regex)
- Source display: Show which Kubernetes resource each image comes from (`-s`)
- Output formats: `table`, `json`, `yaml`
- ECR integration: Flow to push images to AWS ECR

## Quick Start

```bash
# Installation (Homebrew)
brew tap enbiyagoral/krane
brew install enbiyagoral/krane/krane

# Help
krane help

# Examples
krane list -A                 # List images across all namespaces
krane list -n kube-system     # Only images in kube-system
krane list -A -i "nginx"      # Show images that contain NGINX
krane list -A -s              # Show with source information
krane push -r eu-west-1       # Push to ECR (select region)
```

## Commands

- `list`: Lists images from Kubernetes pods
- `push`: Pushes images to AWS ECR

See the dedicated pages for details:
- [[List]]
  - [[Filters]]
  - [[Show Sources]]
- [[Push]]
  - [[Push — Core Flags]]
  - [[Push — Filters]]
  - [[Push — Concurrency]]
