# 15. OpenTofu Version Timeline

**Goal:** Remember the major milestones from the source guide.

| Period | Milestone |
|---|---|
| August 2023 | Terraform license changed from MPL 2.0 to BSL 1.1; community fork initiative began |
| September 2023 | Project renamed OpenTofu and joined the Linux Foundation |
| January 2024 | OpenTofu 1.6.0 first stable release |
| 2024 | 1.7 encryption; 1.8 backend variables; 1.9 provider `for_each` and `-exclude` |
| 2025 | 1.10 OCI registries; 1.11 `enabled` and ephemeral resources; 1.12 language block |
| September 2026 | OpenTofu 1.13.0 release, as stated in the source guide |

## Analogy
A version timeline is like a product's service history. It tells you when capabilities arrived and helps explain why a configuration may work on one version but not another.

## Revision tips
- Learn the major feature-to-version associations.
- Pin CLI versions in CI/CD.
- Read release notes before upgrading.
- Check the current patch and support dates on the official release page.

## Interview questions
1. **Why is version history useful?** It helps identify when a feature became available and diagnose compatibility issues.
2. **Should production pipelines use an unpinned latest version?** No. Pin and test the version.
3. **Where should you verify current releases?** The official OpenTofu release index and documentation.
