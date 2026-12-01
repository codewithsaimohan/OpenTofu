# 13. Testing OpenTofu Configuration

**Goal:** Catch configuration problems before relying on infrastructure changes.

## Test files
OpenTofu supports test files with the `.tftest.hcl` extension.

A simplified example:

```hcl
run "check_plan" {
  command = plan

  assert {
    condition     = aws_s3_bucket.logs.bucket == "example-logs-12345"
    error_message = "Unexpected bucket name"
  }
}
```

Run tests:

```bash
tofu test
```

## Test modes
- `command = plan` checks planned configuration behavior without applying the infrastructure.
- `command = apply` creates real infrastructure for the test and cleans it up at the end when the test completes normally.

## Analogy
Testing is like checking a building model and its measurements before construction. It helps catch mistakes before they become expensive changes.

## Best practices
- Use a sandbox account for apply-based tests.
- Use test-specific names and variables.
- Clean up test resources and review failures.
- Keep tests focused on important expected behavior.

## Interview questions
1. **What file extension is used for OpenTofu tests?** `.tftest.hcl`.
2. **Does a plan-based test create resources?** It evaluates a plan and does not apply infrastructure.
3. **Why use a sandbox for apply tests?** Apply tests can create real billable resources.
