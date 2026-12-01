# 08. OpenTofu Day-to-Day Workflow

**Goal:** Understand the normal lifecycle commands.

## Standard workflow

```bash
tofu init
tofu fmt -recursive
tofu validate
tofu plan -out=tfplan
tofu apply tfplan
tofu output
```

| Command | Purpose |
|---|---|
| `tofu init` | Initialize backend and download providers/modules |
| `tofu fmt` | Format configuration |
| `tofu validate` | Validate syntax and types |
| `tofu plan` | Preview proposed changes |
| `tofu apply` | Apply changes |
| `tofu destroy` | Destroy managed infrastructure |
| `tofu output` | Display output values |
| `tofu show` | Inspect a plan or state snapshot |

## Analogy
It is like planning a home renovation: prepare the tools (`init`), check the drawings (`validate`), review the work order (`plan`), then perform the work (`apply`).

## Useful flags

```bash
tofu plan -var-file="dev.tfvars"
tofu plan -out="tfplan"
tofu apply "tfplan"
tofu apply -lock-timeout=5m
```

## Remember
Always review the plan before applying. A saved plan can help ensure the approved plan is the one applied.

## Interview questions
1. **What does `tofu init` do?** Initializes the working directory, backend, providers, and modules.
2. **Does `tofu plan` change infrastructure?** No, it previews proposed actions.
3. **Why use a saved plan in CI/CD?** It allows the reviewed plan to be applied rather than generating a different plan at apply time.
