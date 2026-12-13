<!-- Generated: 2026-04-06 | Updated: 2026-04-06 -->

# airflow-operator

## Purpose
Manages Apache Airflow deployments on Kubernetes. Handles creation, configuration, and lifecycle management of Airflow clusters including webserver, scheduler, and worker components.

## Key Files
| File | Description |
|------|-------------|
| `go.mod` | Go module dependencies (`github.com/zncdatadev/airflow-operator`) |
| `Makefile` | Build and development commands |
| `PROJECT` | Kubebuilder project metadata |
| `Dockerfile` | Operator container image build |

## Subdirectories
| Directory | Purpose |
|-----------|---------|
| `api/v1alpha1/` | CRD types: `AirflowCluster` |
| `cmd/` | Operator entry point (`main.go`) |
| `config/` | Kubernetes manifests and kustomize configs |
| `deploy/` | Helm chart for operator deployment |
| `internal/controller/` | Reconciliation controllers |
| `internal/util/` | Utility functions |
| `test/e2e/` | End-to-end test suites |

## For AI Agents

### Working In This Directory
- Standard Kubebuilder operator structure
- Uses `github.com/zncdatadev/operator-go` framework for reconciliation
- Run `make test` for unit tests
- Run `make deploy` to deploy to cluster
- Go module: `github.com/zncdatadev/airflow-operator`

### Testing Requirements
- E2E tests in `test/e2e/`
- Requires a running Kubernetes cluster
- Uses Ginkgo/Gomega test framework

### Common Patterns
- Controllers in `internal/controller/`
- CRDs use `v1alpha1` API version
- Follows `operator-go` `GenericReconciler` pattern

## Dependencies

### Internal
- `../operator-go` — Shared operator framework (`github.com/zncdatadev/operator-go v0.13.0`)

### External
- `sigs.k8s.io/controller-runtime v0.23.3`
- `k8s.io/client-go v0.35.4`
- `k8s.io/api v0.35.4`
- Go 1.25+

<!-- MANUAL: Any manually added notes below this line are preserved on regeneration -->

### AI Worktree Development Mode

Use a separate Git worktree and a descriptive branch for each task. Reuse a worktree
provisioned by your development tool. For a manual checkout, run
`git worktree add -b <branch> .worktree/<task> <base-ref>` from the repository root.

Work and commit in that checkout. If API types change, run `make generate` and
`make manifests`. Run `make lint` and `make test` before submitting code changes.
After the work is saved, remove a clean manual checkout with
`git worktree remove .worktree/<task>`. Let the tool manage its own checkouts.
