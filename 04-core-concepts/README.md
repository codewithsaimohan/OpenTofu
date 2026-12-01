# 04. OpenTofu Core Concepts

**Goal:** Learn the building blocks used in every OpenTofu project.

| Concept | Meaning | Example |
|---|---|---|
| Configuration | Desired infrastructure definition | `.tf` files |
| Provider | Plugin for a platform/API | AWS, AzureRM, Google |
| Resource | Object OpenTofu manages | `aws_vpc` |
| Data source | Reads an existing object | `data.aws_ami` |
| Module | Reusable group of configuration | `module.network` |
| State | Maps configuration to real objects | `terraform.tfstate` |
| Plan | Preview of changes | `tofu plan` |
| Variable | Input to a module | `var.region` |
| Local | Internal calculated value | `local.name_prefix` |
| Output | Exposes a result | `output "vpc_id"` |
| Workspace | Separate state instance | `staging` |

## Analogy
A construction project has a blueprint (configuration), specialist contractors (providers), rooms and equipment (resources), a progress register (state), and a proposed work schedule (plan).

## Example: resource vs data source

```hcl
# Creates/manages a bucket
resource "aws_s3_bucket" "logs" {
  bucket = "example-logs-12345"
}

# Reads an existing bucket
data "aws_s3_bucket" "existing" {
  bucket = "company-shared-logs"
}
```

## Remember
- Resource = manage an object.
- Data source = read information.
- Module = reuse configuration.
- State = record what is managed.

## Interview questions
1. **Resource vs data source?** A resource manages lifecycle; a data source reads existing information.
2. **What is state used for?** It maps configuration addresses to real infrastructure objects and stores attributes.
3. **What is a module?** A reusable collection of OpenTofu configuration files.
