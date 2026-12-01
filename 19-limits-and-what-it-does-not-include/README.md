# 19. OpenTofu Limits and What It Does Not Include

**Goal:** Know where OpenTofu fits in a wider DevOps toolchain.

## What OpenTofu does well
- Defines infrastructure declaratively.
- Creates, updates, and destroys provider-managed resources.
- Tracks managed objects through state.
- Supports reusable modules and multi-cloud workflows.

## What it does not replace
| Need | Typical complementary tool |
|---|---|
| OS configuration and package management | Ansible, cloud-init |
| Container orchestration | Kubernetes |
| CI/CD workflow orchestration | Jenkins, GitHub Actions, Azure Pipelines |
| Metrics and dashboards | Prometheus, Grafana |
| Log analytics | Splunk, cloud-native logging |
| Secret storage | Cloud secret managers / Vault |

OpenTofu does not itself provide every commercial HCP Terraform capability. It also does not guarantee every Terraform feature is available.

## Analogy
OpenTofu is the construction team that builds the building's infrastructure. It is not the facilities team that operates every service inside the building forever.

## Interview questions
1. **Can OpenTofu replace Ansible?** Not completely. OpenTofu provisions infrastructure; Ansible commonly configures operating systems and applications.
2. **Does OpenTofu include monitoring?** No. Integrate monitoring tools such as Prometheus and Grafana.
3. **Does OpenTofu provide a complete hosted collaboration platform?** The OpenTofu project does not provide the same commercial HCP Terraform platform.
