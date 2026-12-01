# 02. Why OpenTofu Exists

**Goal:** Understand the history and purpose of the OpenTofu project.

## In simple words
In August 2023, HashiCorp changed Terraform's license from MPL 2.0 to BSL 1.1. The community started the OpenTF initiative, which became **OpenTofu** and joined the Linux Foundation.

OpenTofu aims to remain an open-source, community-governed IaC tool under the **MPL 2.0** license.

## Analogy
Imagine a popular community recipe book becoming restricted for certain commercial uses. The community creates a separately maintained version that keeps the recipe book open under a permissive community-friendly process. OpenTofu emerged from a similar community response to Terraform's license change.

## Key points
- OpenTofu is a community fork of Terraform.
- It is hosted by the Linux Foundation.
- Its CLI is licensed under MPL 2.0.
- It aims to maintain broad compatibility with Terraform configurations, providers, and state.
- Cloud providers/plugins have their own licenses; they were not automatically relicensed with Terraform CLI.

## Remember
OpenTofu was created mainly in response to the Terraform CLI license change, not because Terraform's IaC workflow stopped working.

## Interview questions
1. **Why was OpenTofu created?**  
   To provide a community-governed, open-source continuation after Terraform's license changed to BSL 1.1.
2. **Is OpenTofu a fork of Terraform?**  
   Yes. It originated as a community fork.
3. **Who maintains OpenTofu?**  
   It is a Linux Foundation project with community governance.
