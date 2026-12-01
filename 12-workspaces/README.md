# 12. OpenTofu Workspaces

**Goal:** Learn how workspaces separate state instances.

## What is a workspace?
A workspace is a named state instance associated with the same configuration and backend. For example, `default`, `dev`, and `test` can each have separate state.

## Commands

```bash
tofu workspace list
tofu workspace new dev
tofu workspace select dev
tofu workspace show
tofu workspace delete dev
```

Use `terraform.workspace` in HCL to refer to the active workspace name.

## Analogy
Imagine one building blueprint used for several model houses. Each model house has its own inventory record. Workspaces provide separate state records while using the same configuration.

## Important caution
Workspaces do not provide full security or configuration isolation. For production environments with different access controls or blast-radius requirements, separate root modules or backend state locations may be more suitable.

Always check the active workspace before applying:

```bash
tofu workspace show
tofu plan
```

## Interview questions
1. **What is a workspace?** A named state instance for a configuration.
2. **Do workspaces create separate copies of configuration?** No, they share the same configuration.
3. **Are workspaces a security boundary?** No. Use backend permissions and environment separation for security.
