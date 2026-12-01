# 05. OpenTofu Project Layout

**Goal:** Organize configuration so it is easy to maintain and review.

## Example structure

```text
aws-infrastructure/
├── versions.tf
├── providers.tf
├── backend.tf
├── variables.tf
├── terraform.tfvars
├── main.tf
├── outputs.tf
└── modules/
    └── network/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

## File purpose

| File | Purpose |
|---|---|
| `versions.tf` | CLI and provider version constraints |
| `providers.tf` | Provider source, version, and configuration |
| `backend.tf` | State backend configuration |
| `variables.tf` | Input variable declarations |
| `terraform.tfvars` | Input values |
| `main.tf` | Main resources and module calls |
| `outputs.tf` | Values to expose |
| `.terraform.lock.hcl` | Provider version/checksum lock file |

OpenTofu loads `.tf` and `.tf.json` files in the working directory; the filenames above are organizational conventions.

## Analogy
Think of a well-organized office: HR files, finance files, and project files are separated so people can quickly find what they need. Splitting configuration by purpose makes infrastructure code easier to navigate.

## Example variable file

```hcl
# variables.tf
variable "environment" {
  type = string
}

# terraform.tfvars
environment = "dev"
```

## Remember
- Commit `.terraform.lock.hcl`.
- Do not commit state files, secrets, or sensitive `.tfvars` files.
- Keep reusable components in modules.

## Interview questions
1. **Is `main.tf` mandatory?** No. OpenTofu loads all `.tf` files in the directory.
2. **Why commit `.terraform.lock.hcl`?** To keep provider selections/checksums consistent across machines and CI.
3. **Should state files be committed to Git?** No. Store state securely using an appropriate backend.
