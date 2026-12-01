# 11. Providers, Modules, and Registries

**Goal:** Understand how OpenTofu connects to platforms and reuses code.

## Providers
A provider is a plugin that translates OpenTofu configuration into API operations for a platform or service.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

## Modules
A module is a reusable collection of configuration files.

```hcl
module "network" {
  source = "./modules/network"
}
```

## Registries
Registries distribute providers and modules. OpenTofu uses `registry.opentofu.org` as its default registry; sources can also be specified explicitly.

## Lock file
`.terraform.lock.hcl` records selected provider versions and checksums. Commit it to source control.

## Analogy
A provider is like a translator who speaks to AWS or Azure. A module is like a reusable building plan. A registry is like a catalogue where you find those plans and tools.

## Remember
- `tofu init` installs required providers and modules.
- Pin provider versions intentionally.
- Review lock-file changes in pull requests.
- Provider and module versions are separate from the OpenTofu CLI version.

## Interview questions
1. **What is a provider?** A plugin that lets OpenTofu interact with a platform or service API.
2. **What is a module?** A reusable set of OpenTofu configuration.
3. **Why is the lock file important?** It helps ensure consistent provider versions and checksums across environments.
