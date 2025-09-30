Core flags specific to the `push` command. Global flags like `-n|--namespace`, `-A|--all-namespaces`, and `-r|--region` also apply.

## `--prefix string`
ECR repository prefix/namespace used when creating target repositories. Default: `krane`.

## `-d, --dry-run`
Show what would be pushed without actually performing the transfer.

## `-p, --platform os/arch`
Limit mirroring to a single platform (e.g., `linux/amd64`). If omitted, multi-arch manifests are mirrored when available.

## `-S, --skip-existing`
Skip mirroring if the target ECR tag already exists.

## `-c, --max-concurrent int`
Maximum number of concurrent image transfers. Must be between 1 and 50. Default: `3`.
