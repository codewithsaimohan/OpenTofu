# 18. OpenTofu CI/CD and Automation

**Goal:** Run infrastructure changes consistently and securely through a pipeline.

## Example pipeline steps

```bash
tofu fmt -check -recursive
tofu init -input=false
tofu validate
tofu plan -input=false -out=tfplan
# Review/approve the plan
tofu apply -input=false tfplan
```

## Analogy
A CI/CD pipeline is like an airport security and boarding process. Code checks are the security checks, the plan is the flight manifest, approval is boarding authorization, and apply is the actual departure.

## Recommended controls
- Store credentials in the CI platform's secret manager.
- Prefer short-lived identity federation/OIDC where supported.
- Use least-privilege cloud permissions.
- Pin the OpenTofu CLI and provider versions.
- Review and approve plans before production apply.
- Use remote state with locking.
- Restrict who can run apply.
- Avoid printing secrets in pipeline logs.

## Interview questions
1. **How do you secure credentials in an OpenTofu pipeline?** Use a secret manager or short-lived federated identity, least privilege, and avoid hardcoding secrets.
2. **Why separate plan and apply stages?** To review and approve the proposed changes before deployment.
3. **How do you prevent concurrent applies?** Use backend state locking and pipeline concurrency controls.
