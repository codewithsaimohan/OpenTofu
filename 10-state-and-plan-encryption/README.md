# 10. State and Plan Encryption

**Goal:** Understand why state and plan files need protection.

## Why encrypt?
State and saved plan files can contain sensitive information, including infrastructure details and values returned by providers. OpenTofu supports client-side encryption for state and plan data.

OpenTofu introduced this capability in version 1.7.

## Analogy
A state file is like a confidential company register. Access permissions are like locking the filing cabinet; encryption is like placing the documents in a locked safe as well.

## Conceptual configuration shape

```hcl
terraform {
  encryption {
    # Configure key provider and method
    # according to the official documentation.
  }
}
```

The exact key-provider and method configuration must follow the documentation for the OpenTofu version in use.

## Best practices
- Store encryption keys in a secure secret manager.
- Never commit passphrases or keys to Git.
- Restrict backend access as well as encrypting data.
- Plan key rotation and recovery before production use.
- Keep secure backups of key material.

## Critical warning
If the required key material is lost, encrypted state may become unreadable. Test encryption and recovery procedures before enabling it for important environments.

## Interview questions
1. **Why encrypt state?** State can contain sensitive values and infrastructure metadata.
2. **Does encryption replace backend access controls?** No. Use both encryption and least-privilege access.
3. **What if the encryption key is lost?** The encrypted data may not be recoverable; protect and back up key material.
