# 16. Migrating from Terraform to OpenTofu

**Goal:** Move carefully without risking infrastructure state.

## Migration checklist
1. Record the Terraform CLI and provider versions.
2. Review the configuration for Terraform-only features.
3. Back up state and record the current workspace.
4. Test with a copy of state or a separate backend key.
5. Install the target OpenTofu version.
6. Run `tofu init` in the test copy.
7. Review provider lock-file changes.
8. Run `tofu validate` and `tofu plan`.
9. Investigate unexpected create, update, or destroy actions.
10. Repeat checks for each workspace before production migration.

## Example command sequence

```bash
tofu version
tofu init
tofu validate
tofu plan
```

Do not run production `apply` merely to test whether initialization works.

## Analogy
Moving from one bank to another: first verify the account details and transfer a small test amount. Do not close the old account until the new one is confirmed.

## Important cautions
- State compatibility is not a guarantee that every feature is interchangeable.
- Keep an untouched state backup.
- Avoid combining migration with provider upgrades.
- Test rollback; a state written by newer features may not be usable by an older CLI.

## Interview questions
1. **What is the safest way to test migration?** Use a state copy or separate backend and inspect the plan.
2. **What should you check before migration?** CLI versions, provider versions, unsupported features, state backups, and workspaces.
3. **Can you switch back automatically after applying with OpenTofu?** Do not assume so; test state and feature compatibility before rollback.
