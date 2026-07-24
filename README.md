# Musteryard

Musteryard is a monorepo containing the packages that make up the Musteryard project:

- [`packages/operator`](packages/operator/README.md) - the Kubernetes operator that runs coding agents on Kubernetes.
- `packages/executor` - the task executor executable (in progress).
- `packages/dashboard` - the dashboard executable (in progress).

Each package is its own Go module. See the README in each package directory for package-specific setup and usage instructions.
