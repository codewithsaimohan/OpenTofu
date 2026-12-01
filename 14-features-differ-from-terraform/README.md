# 14. OpenTofu Features That Differ from Terraform

**Goal:** Recognize notable OpenTofu additions and version requirements.

## Features listed in the source guide

| Feature | Introduced in OpenTofu |
|---|---:|
| Client-side state/plan encryption | 1.7 |
| Provider-defined functions | 1.7 |
| Variables in backend configuration | 1.8 |
| Variables/locals in module source | 1.8 |
| Provider `for_each` | 1.9 |
| `-exclude` for plan/apply | 1.9 |
| OCI registries | 1.10 |
| `enabled` meta-argument | 1.11 |
| Ephemeral resources and write-only attributes | 1.11 |
| `language` block | 1.12 |
| `convert` and `assume...` functions | 1.13 |

Feature support is version-specific. Check the official documentation before using a feature in shared modules.

## Analogy
Think of two editions of a software tool. They share the same foundation, but each edition adds different features over time. Always check which edition your environment runs.

## Practical check

```bash
tofu version
tofu -help
```

Then check the documentation for that exact version.

## Interview questions
1. **Which OpenTofu version introduced client-side state encryption?** Version 1.7.
2. **Why should you check feature versions?** A configuration may fail if the CLI version is older than the feature it uses.
3. **Can you assume Terraform and OpenTofu features are identical?** No. They have diverged.
