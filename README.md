# Musteryard

Run coding agents on Kubernetes with ease by deploying them using Musteryard. Running agents can feel like mustering cattle in a yard to help control the herd.

I made this operator to help me run small agents at home to write code, and I use this as a prototype for my work to help me understand how to handle coding agents effectively in a distributed environment.

## Getting Started

### Prerequisites

- [Go](https://go.dev/) 1.24 or later
- [kubectl](https://kubernetes.io/docs/reference/kubectl/)
- [kind](https://kind.sigs.k8s.io/) (for local development) or access to a Kubernetes cluster
- [docker](https://www.docker.com/) or [podman](https://podman.io/) (for building container images)

> **Tip**: The `.devcontainer/` configuration provides a ready-to-use environment with all tools pre-installed. Open this project in VS Code with the Dev Containers extension for the easiest setup.

### Running Locally (Development)

The quickest way to develop and test the operator is to run it locally against a cluster:

1. **Start a local cluster with kind** (optional, or use an existing cluster):
   ```bash
   kind create cluster --name musteryard
   ```

2. **Install the CRDs** into the cluster:
   ```bash
   make install
   ```

3. **Run the controller locally**:
   ```bash
   make run
   ```

This watches for custom resources and reconciles them. The controller runs in foreground mode with verbose logging, making debugging easy.

### Deploying to Kubernetes

To deploy the operator to a Kubernetes cluster:

1. **Build and push the operator image**:
   ```bash
   make docker-build docker-push IMG=<your-registry>/musteryard:<tag>
   ```

2. **Deploy the operator**:
   ```bash
   make deploy IMG=<your-registry>/musteryard:<tag>
   ```

   This installs the CRDs and deploys the operator deployment into the `musteryard-system` namespace.

3. **Verify the installation**:
   ```bash
   kubectl get pods -n musteryard-system
   ```

### Development Workflow

| Task | Command |
|------|---------|
| Generate CRDs & RBAC from Go structs | `make manifests` |
| Generate DeepCopy code | `make generate` |
| Build the manager binary | `make build` |
| Run linter | `make lint` |
| Run unit tests | `make test` |
| Run e2e tests (requires kind) | `make test-e2e` |
| Generate a consolidated install YAML | `make build-installer` |
| Build cross-platform image | `make docker-buildx` |

### Adding a New API

This project uses [Kubebuilder](https://book.kubebuilder.io/). To scaffold a new API (CRD + controller):

```bash
kubebuilder create api --group <group> --kind <Kind> --versions v1
```

Then implement the controller logic in `internal/controller/` and add a reconciler setup in `cmd/main.go`.

### Building a Distribution Bundle

For OpenShift OperatorHub or OLM deployments:

```bash
make bundle VERSION=<version>
make bundle-build
make bundle-push
```
