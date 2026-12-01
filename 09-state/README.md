# 09. OpenTofu State Management

**Goal:** Understand how OpenTofu tracks real infrastructure.

## What is state?
The state file maps OpenTofu resource addresses to real resource IDs and stores attributes needed to plan future changes.

Example mapping:

```text
aws_vpc.main  ->  vpc-0123456789abcdef0
```

## Analogy
State is like an asset register for a company. It records which assets exist and which record refers to each asset. If the register is lost or changed incorrectly, managing those assets becomes difficult.

## Local vs remote state

| Local state | Remote state |
|---|---|
| Stored on the machine | Stored in a backend |
| Suitable for simple individual learning | Better suited to team workflows |
| Harder to share safely | Can support access controls and locking |

## Useful commands

```bash
tofu state list
tofu state show aws_vpc.main
tofu state mv aws_instance.old aws_instance.new
tofu state rm aws_instance.example
```

`state rm` removes the binding from state; it does **not** delete the real cloud resource.

## Best practices
- Use a remote backend for shared environments.
- Enable locking where supported.
- Restrict access to state; it may contain sensitive values.
- Back up state before state operations.
- Never manually edit state unless following a deliberate recovery procedure.

## Interview questions
1. **What happens if the state file is deleted?** OpenTofu loses its tracking information; resources may still exist, but need careful state recovery/import.
2. **What is state locking?** A mechanism to prevent conflicting concurrent state operations.
3. **Does `tofu state rm` delete the cloud resource?** No. It removes the resource from OpenTofu's state tracking.
