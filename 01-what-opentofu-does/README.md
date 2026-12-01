# 01. What OpenTofu Does

**Goal:** Understand what OpenTofu is and what problem it solves.

## In simple words

OpenTofu is an open-source **Infrastructure as Code (IaC)** tool. You describe infrastructure in HCL files, then use the `tofu` command to create, update, and delete it.

It works with cloud and service APIs through **providers**. It can manage networks, virtual machines, disks, DNS records, and other resources supported by a provider.

## Analogy
Think of building a house. Instead of explaining every brick to a contractor each time, you give them a blueprint. OpenTofu configuration is the blueprint; the provider is the contractor who communicates with the cloud platform.

## Small example

```hcl
resource "aws_s3_bucket" "example" {
  bucket = "my-example-bucket-12345"
}
```

This declares the desired S3 bucket. The AWS provider performs the API operations.

## Main workflow

| Step | Command | What it does |
|---|---|---|
| Initialize | `tofu init` | Sets up providers, modules, and backend |
| Validate | `tofu validate` | Checks configuration |
| Preview | `tofu plan` | Shows proposed changes |
| Apply | `tofu apply` | Makes the changes |
| Destroy | `tofu destroy` | Removes managed resources |

## Remember
- OpenTofu is declarative: describe the desired result, not every API step.
- OpenTofu CLI does not directly call every cloud API; providers do that.
- Configuration is commonly stored in `.tf` files.

## Interview questions
1. **What is OpenTofu?**  
   An open-source IaC tool used to define and manage infrastructure through configuration files.
2. **Is OpenTofu cloud-specific?**  
   No. It supports multiple platforms through providers.
3. **What is the difference between `plan` and `apply`?**  
   `plan` previews changes; `apply` executes them.
