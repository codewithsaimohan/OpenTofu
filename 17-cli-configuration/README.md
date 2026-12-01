# 17. OpenTofu CLI Configuration

**Goal:** Understand user-level CLI settings.

CLI configuration can control provider installation, registry credentials, and plugin caching.

## Common uses
- Authenticate to private registries with `tofu login`.
- Configure provider installation mirrors.
- Configure a plugin cache to reduce repeated downloads.
- Use `TF_CLI_CONFIG_FILE` to point to a specific CLI configuration file.

OpenTofu can use `.tofurc` or `tofu.rc` in the home directory; Terraform-compatible filenames may also be recognized as described in the CLI documentation.

## Analogy
CLI configuration is like the preferences panel of an application. It changes how the tool behaves for the user or runner without changing the infrastructure configuration itself.

## Practical checks

```bash
echo "$TF_CLI_CONFIG_FILE"
tofu version
tofu init
```

The environment-variable command above is for Unix-like shells; use the equivalent command for your operating system.

## Security
Protect configuration files that contain registry credentials. Prefer approved secret stores and short-lived credentials where supported.

## Interview questions
1. **What is the purpose of CLI configuration?** To customize settings such as credentials and provider installation behavior.
2. **What does a provider mirror do?** It lets the CLI install providers from a configured local or internal source.
3. **Why protect the CLI config file?** It may contain authentication tokens or other sensitive settings.
