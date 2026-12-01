# 06. OpenTofu Language Basics

**Goal:** Read and write basic HCL configuration.

## 1. Provider

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}
```

## 2. Variable and resource

```hcl
variable "bucket_name" {
  type = string
}

resource "aws_s3_bucket" "app" {
  bucket = var.bucket_name
}
```

## 3. Output

```hcl
output "bucket_id" {
  value = aws_s3_bucket.app.id
}
```

## 4. `count` vs `for_each`

```hcl
resource "aws_iam_user" "team" {
  for_each = toset(["alice", "bob"])
  name     = each.value
}
```

Use `count` for a number of similar instances. Use `for_each` when each item has a meaningful key or identity.

## 5. Data source

```hcl
data "aws_caller_identity" "current" {}
```

Reads information about the authenticated AWS identity; it does not create an identity.

## Analogy
HCL is like a recipe: variables are ingredients, resources are the dishes to prepare, and outputs are the finished results you want to show.

## Remember
- `var.x` references an input variable.
- `local.x` references a local value.
- `each.key` and `each.value` are used with `for_each`.
- `count.index` is used with `count`.

## Interview questions
1. **`count` vs `for_each`?** `count` addresses instances by numeric index; `for_each` addresses them by key.
2. **What is `depends_on`?** It declares an explicit dependency when OpenTofu cannot infer the required ordering.
3. **What is a dynamic block?** It generates repeated nested configuration blocks from a collection.
