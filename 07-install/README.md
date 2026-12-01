# 07. Installing OpenTofu

**Goal:** Install the CLI and verify that it works.

Use the official [installation guide](https://opentofu.org/docs/intro/install/) for the latest platform-specific instructions.

## Homebrew example

```bash
brew install opentofu
tofu version
```

Other supported installation methods include official packages, standalone binaries, Snap, and container images.

## Verify installation

```bash
tofu version
tofu -help
```

## Analogy
Installing OpenTofu is like installing a compiler or command-line utility: the installation puts the executable on your machine; your terminal uses it to run commands.

## Important checks
- Confirm the binary is available in `PATH`.
- Pin the CLI version used by a team or CI pipeline.
- Confirm providers support the runner's operating system and CPU architecture.
- Use official installation instructions rather than downloading unknown binaries.

## Interview questions
1. **How do you verify OpenTofu installation?** Run `tofu version`.
2. **Why pin the CLI version?** To avoid unexpected behavior changes between local and CI runs.
3. **Does installing OpenTofu install cloud providers automatically?** No. Providers are installed during `tofu init` based on configuration.
