# 03. OpenTofu vs Terraform

**Goal:** Know the important similarities and differences.

## Quick comparison

| Area | OpenTofu | Terraform |
|---|---|---|
| CLI command | `tofu` | `terraform` |
| Configuration | HCL, `.tf` | HCL, `.tf` |
| CLI license | MPL 2.0 | BSL 1.1 for post-1.5 releases |
| Project steward | Linux Foundation | HashiCorp (IBM) |
| Default registry | `registry.opentofu.org` | `registry.terraform.io` |
| State filename | Usually `terraform.tfstate` | Usually `terraform.tfstate` |
| Client-side state encryption | Built in | No equivalent in the open CLI |

Both tools use similar configuration syntax and provider plugins, but they have diverged. Same-looking version numbers do not guarantee the same features or behavior.

## Analogy
Think of two smartphones that started from a similar design. Their basic buttons may look familiar, but their operating systems and newer features can differ. Do not assume every new feature on one exists on the other.

## Example
Terraform command:

```bash
terraform init
terraform plan
```

OpenTofu equivalent:

```bash
tofu init
tofu plan
```

## Migration reminder
Before switching:
1. Check Terraform-only features in your configuration.
2. Back up state.
3. Test `tofu init` and `tofu plan` against a copy or test backend.
4. Review provider and lock-file changes.

## Interview questions
1. **Can Terraform modules be used in OpenTofu?**  
   Generally yes, when they use compatible language features and providers. Test the module with the target OpenTofu version.
2. **Are state files compatible?**  
   OpenTofu aims for Terraform state compatibility, but test with a backup and check version/feature constraints.
3. **Can every Terraform feature be used in OpenTofu?**  
   No. The projects have diverged; verify each feature in the relevant version's documentation.
