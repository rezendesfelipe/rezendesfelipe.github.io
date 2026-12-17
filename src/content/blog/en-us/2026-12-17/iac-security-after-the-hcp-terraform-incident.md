---
title: "IaC security after the HCP Terraform incident: what changes in your pipeline"
description: "What we know about the HCP Terraform incident, why your IaC control plane is a tier zero system, and practical defenses for state, credentials, supply chain and policy."
pubDate: 2026-12-17
heroImage: ../../../../assets/blog/iac-security-hcp-terraform-en.webp
author:
  name: "Felipe Rezende"
  role: "Cloud & DevOps Architect"
  url: "https://www.linkedin.com/in/rezendesfelipe/"
category: "Cloud & DevOps"
tags: ["terraform", "opentofu", "iac", "devsecops", "supply-chain", "oidc", "tfstate", "policy-as-code", "azure"]
readingTime: "13 min"
translationKey: iac-security-hcp-terraform
lang: "en"
draft: false
---

> **TL;DR**
> - Between December 5 and 15, 2026, HashiCorp dealt with an attack on its CI systems and then with unauthorized access to HCP Terraform, which stayed suspended for about five and a half days. A "small subset" of customers was impacted and notified directly.
> - HashiCorp has **not disclosed** how the intruder got in, what data was read, or whether the two events are connected. Anything beyond the official bulletin is a hypothesis.
> - The lesson applies to every IaC platform, managed or self-run: wherever `plan` and `apply` execute holds your state, variables, tokens and trust relationships with your cloud. It is a **tier zero** system.
> - Defenses that pay off now: credential inventory and rotation, OIDC with exact subjects and separate plan and apply roles, secrets out of state, a lock file with hashes, pinned modules, policy as code in the pipeline, and exported audit logs.

---

> **How to read this article.** Every link points to an official statement, documentation or published research. I keep what HashiCorp confirmed apart from what third parties reported. When an idea is mine and not the source's, I mark it as **my reading**. The code is simplified to explain the design: adapt names, versions and permissions and try it in dev first. Facts checked on December 17, 2026. HashiCorp has closed its review of the signing keys, but it has not disclosed the cause or the scope of the HCP Terraform access.

---

## What happened

The primary source is bulletin [HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-15-2026/78844), updated several times, together with the [incident status page](https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W). Times are UTC, as in the bulletin.

| Date | What HashiCorp confirmed |
|---|---|
| Dec 5 | Identified potentially malicious activity in its CI systems and started containment. |
| Dec 7, 18:51 | Published the bulletin, restricted new releases, began rotating credentials and shared indicators of compromise (three IPs, two domains). |
| Dec 8, 21:49 | Found no evidence that the Signore1 signing key was compromised or exfiltrated, and no unauthorized signing between Dec 4 and 8. |
| Dec 9, 16:13 | Identified unauthorized access within HCP Terraform and suspended the service. Self-managed Terraform, Vault, Packer, Boundary, Consul and Nomad were not affected. |
| Dec 11, 18:25 | Said "a small subset of customers have been impacted" and were notified directly. |
| Dec 15, 05:33 | Service fully restored (evening of Dec 14, US time). Auto-apply turned off on every workspace. Audit log retention extended back to Nov 26 for Standard and Premium tiers until Dec 28, then back to the usual 14 days. Signing key review closed: no unauthorized signing between Dec 4 and 12. Each organization turns operations and auto-apply back on itself. |

At restoration, HashiCorp listed its hardening: rotated cloud, service-to-service, source control and internal cryptographic credentials; new network segmentation and trust policies; rebuilt HCP Terraform hosting and deployment infrastructure; and removed **all bots** from its GitHub organization. It also says it verified its releases and 16 official distribution channels, the Terraform Registry included. Third-party, community and partner providers were **out of scope**.

### What third parties reported

[Aikido Security](https://www.aikido.dev/blog/hcp-terraform-unauthorized-access) and [BleepingComputer](https://bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services) report that two HashiCorp GitHub automation accounts pushed secret-stealing workflows and tests to 12 repositories, and that credentials left the CI of at least six of them, including the AWS, Azure and Google providers. According to those reports, nothing reached a default branch or a release. HashiCorp has not confirmed these details.

### What customers reported

According to [TechTarget](https://www.techtarget.com/news/hashicorps-sparse-crisis-comms-erode-customer-trust/877236/), Ataccama revoked HCP Terraform's access to its AWS and Azure accounts within hours of the suspension and finished rotating secrets by Dec 13. It could not get its state files back from HashiCorp, so it rebuilt state in house. The same story says LanceDB moved its migration to an in-house tool forward. On the Microsoft side, the [Azure Verified Modules](https://azure.github.io/Azure-Verified-Modules/news/hcp-terraform-incident-hcsec-2026-64/) team kept releasing modules on GitHub but could not publish them to the Terraform Registry during the outage; the delayed versions shipped after the restore.

### What we still don't know

- How and when access to HCP Terraform began.
- Whether customer state, variables, tokens or credentials were read.
- Whether the CI attack and the HCP Terraform access are connected.
- What made a customer count as "impacted".

The [Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-hcp-terraform-breach-state-credentials-202/) makes the same point: the list of "exposed assets" going around is a list of what HCP Terraform **stores**, not of what was confirmed as accessed.

## Why it matters if you run Terraform

An IaC pipeline needs permission to create, change and destroy infrastructure. Whoever controls where it runs effectively controls your cloud. CSA recommends classifying IaC control planes as **tier zero**, alongside your identity provider.

That holds for HCP Terraform and every alternative: Terraform Enterprise, Spacelift, env0, Scalr, Atlantis, or your own GitHub Actions with a state bucket. The incident only made it visible.

It isn't the first time either. In January 2023, CircleCI asked [every customer to rotate every secret](https://circleci.com/blog/jan-4-2023-incident-report) after its platform was compromised. GitGuardian's [State of Secrets Sprawl 2026](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/) shows why these events hurt: over 64% of secrets confirmed valid in 2022 still worked in January 2026, and 59% of the compromised machines in the Shai-Hulud 2 dataset were CI/CD runners, not developer laptops.

## Five structural IaC risks

### 1. Plaintext secrets in state

The [Terraform docs](https://developer.hashicorp.com/terraform/language/state/sensitive-data) are blunt: state is a plaintext file that includes any secret values in your configuration, and so are plan files. Marking a variable `sensitive` hides it from terminal output, not from state. Encryption at rest protects the disk, not against anyone with read access to the backend.

### 2. Long-lived credentials

Service principal secrets, IAM access keys and service account keys stored as workspace variables remain valid until someone rotates them. If they leak, the holder walks in without going through your IaC platform and without leaving a trace there.

### 3. OIDC removes the secret but moves the trust

Dynamic credentials are the right path, and I recommend them below. Still, it helps to know what they change. In HCP Terraform, the identity token is [signed by the platform itself](https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/workload-identity-tokens), with issuer `https://app.terraform.io`, and your cloud accepts it according to the trust rule you wrote.

**My reading:** with OIDC there is no static secret to steal, but the token issuer becomes your trust anchor. A broad rule such as `organization:my-org:project:*:workspace:*:run_phase:*` lets any workspace in the organization assume the role. An exact rule per workspace and per phase limits the blast radius to one role. HashiCorp has not said whether workload token signing keys were affected; there is no basis to claim they were.

The same goes for self-hosted agent tokens, user, team and organization tokens, GitHub OAuth connections and installed GitHub Apps. Each of them grants access to something.

### 4. Provider and module supply chain

The [dependency lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock) (`.terraform.lock.hcl`) records the exact version and hashes of each **provider**. It does not cover modules: Terraform picks the newest remote module version that matches the constraint. A `version = "~> 3.0"` on a Registry module, or `?ref=main` on a Git module, pulls unreviewed code on every `init`.

### 5. Auto-apply, drift and short logs

HashiCorp switched auto-apply off on every workspace when it restored the service. That tells you where the risk sits: an apply without human approval executes whatever the plan contains, wherever it came from. And with 14 days of default audit log retention, access that began three weeks before detection leaves no trace on the platform unless you export the logs.

## What to do now if you use HCP Terraform

1. **Check whether HashiCorp or IBM notified you.** If they did, treat every credential stored in or reachable from the organization as compromised and rotate now, as CSA recommends.
2. **Export the audit trail before Dec 28** with the [Audit trails API](https://developer.hashicorp.com/terraform/cloud-docs/api-docs/audit-trails), while the extended retention back to Nov 26 lasts.
3. **Inventory**: variables and variable sets holding credentials, secrets inside state, user, team, organization and agent tokens, VCS connections and OIDC trust rules.
4. **Rotate in the order that cuts exposure fastest**: cloud credentials first, then platform tokens, VCS connections and GitHub Apps, then secrets embedded in state (database passwords, generated keys).
5. **Cross-check cloud logs** (Azure Activity Log, Entra sign-in logs, CloudTrail, Cloud Audit Logs) from Dec 5 onward against the bulletin's IOCs and against the runs you recognize.
6. **Turn auto-apply back on only where it makes sense.** For production, my recommendation is to leave it off.
7. **Hold automatic upgrades** of Terraform and providers, as HashiCorp advised on Dec 7. As of Dec 17 it had not withdrawn that advice or publicly answered [a forum question](https://discuss.hashicorp.com/t/hcsec-2026-64-clarification-on-provider-release-security-and-resuming-automated-upgrades/78944) about when it is safe to resume.

## Defenses for any platform

### Dynamic credentials with exact scope

In Azure, Entra ID federated credentials compare the subject by **exact match**, which works in your favor. In HCP Terraform, use one app registration for plan, with read access, and another for apply, with write access, each with its own federated credential ([docs](https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/azure-configuration)):

```hcl
# HCP Terraform workspace variables
# TFC_AZURE_PROVIDER_AUTH   = true
# TFC_AZURE_PLAN_CLIENT_ID  = <read-only app>
# TFC_AZURE_APPLY_CLIENT_ID = <write app>

resource "azuread_application_federated_identity_credential" "plan" {
  application_id = azuread_application.tf_plan.id
  display_name   = "hcp-aks-core-prod-plan"
  audiences      = ["api://AzureADTokenExchange"]
  issuer         = "https://app.terraform.io"
  subject        = "organization:my-org:project:platform:workspace:aks-core-prod-brs-01:run_phase:plan"
}

resource "azuread_application_federated_identity_credential" "apply" {
  application_id = azuread_application.tf_apply.id
  display_name   = "hcp-aks-core-prod-apply"
  audiences      = ["api://AzureADTokenExchange"]
  issuer         = "https://app.terraform.io"
  subject        = "organization:my-org:project:platform:workspace:aks-core-prod-brs-01:run_phase:apply"
}
```

In GitHub Actions the design is the same with [GitHub's OIDC](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-azure): bind the subject to a protected environment (`repo:my-org/infra:environment:prod`) and require approval on that environment. On AWS, use `StringEquals` on the `sub` claim, not `StringLike` with wildcards.

### Keep secrets out of state

Terraform 1.10 introduced [ephemeral values](https://www.hashicorp.com/blog/ephemeral-values-in-terraform), and 1.11 added [write-only arguments](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only), which are never written to plan or state. Several `azurerm`, `aws` and `google` resources already support them ([list in the announcement](https://hashicorp.com/blog/terraform-1-11-ephemeral-values-managed-resources-write-only-arguments)):

```hcl
ephemeral "random_password" "pg_admin" {
  length  = 32
  special = true
}

resource "azurerm_postgresql_flexible_server" "orders" {
  # ... other arguments
  administrator_login               = "pgadmin"
  administrator_password_wo         = ephemeral.random_password.pg_admin.result
  administrator_password_wo_version = 1 # bump to rotate the password
}
```

Since the value is stored nowhere, you need to save it to a vault in the same flow or, better, remove the password altogether: PostgreSQL Flexible Server and Azure SQL support Entra ID authentication with managed identities. Check each resource's docs for the minimum provider version.

### Remote, encrypted, least-privilege state

If your state lives in Azure Storage, the [azurerm backend](https://developer.hashicorp.com/terraform/language/backend/azurerm) supports OIDC and Entra ID auth instead of account keys:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate-prod-brs-01"
    storage_account_name = "sttfstateprodbrs01"
    container_name       = "tfstate"
    key                  = "aks-core-prod-brs-01.tfstate"
    use_oidc             = true
    use_azuread_auth     = true
  }
}
```

On the storage account, disable shared keys (`shared_access_key_enabled = false`), use a private endpoint, blob versioning and soft delete, and grant `Storage Blob Data Contributor` at container scope to the apply identity only. One state per stack, as in [Part 1 of my stacks series](/en/blog/en-us/2026-11-21/pipeline-parameters-choose-what-to-provision/), also limits what any identity can see.

OpenTofu users get one more layer: [client-side state and plan encryption](https://opentofu.org/docs/language/state/encryption), with keys in Azure Key Vault, AWS KMS, GCP KMS or OpenBao. The backend only ever stores ciphertext.

```hcl
terraform {
  encryption {
    key_provider "azure_vault" "kv" {
      vault_uri      = "https://kv-tfstate-prod-brs-01.vault.azure.net"
      vault_key_name = "tfstate-aks-core-prod-brs-01" # one key per state
      key_length     = 32
    }
    method "aes_gcm" "main" {
      keys = key_provider.azure_vault.kv
    }
    state {
      method   = method.aes_gcm.main
      enforced = true
    }
    plan {
      method   = method.aes_gcm.main
      enforced = true
    }
  }
}
```

On an existing project, the first run needs an `unencrypted` method in a `fallback` block. Back up state and keys first: without the key, the state cannot be read.

### Pinned supply chain

```bash
# Record hashes for every platform that runs this code
terraform providers lock \
  -platform=linux_amd64 \
  -platform=darwin_arm64 \
  -platform=windows_amd64

# In CI, fail if the lock file would change
terraform init -lockfile=readonly
```

Commit `.terraform.lock.hcl`. Pin Registry modules to an exact version (`version = "3.2.1"`) and Git modules to a commit SHA (`?ref=<sha>`). A dependency bump then becomes a reviewed pull request, not a side effect of `init`.

### Policy as code and scanning in the pipeline

Use two layers: static analysis of the code, and evaluation of the plan, which shows what will actually change.

```bash
terraform plan -out tfplan
terraform show -json tfplan > tfplan.json

checkov -f tfplan.json            # built-in security rules
trivy config .                    # tfsec's successor
conftest test tfplan.json -p policy/
```

```rego
# policy/storage.rego
package main

import rego.v1

deny contains msg if {
  some rc in input.resource_changes
  rc.type == "azurerm_storage_account"
  rc.change.after.shared_access_key_enabled == true
  msg := sprintf("%s: disable shared keys and use Entra ID", [rc.address])
}
```

[Checkov](https://github.com/bridgecrewio/checkov) and [Trivy](https://github.com/aquasecurity/tfsec/blob/master/tfsec-to-trivy-migration-guide.md) ship hundreds of ready rules. [OPA with Conftest](https://openpolicyagent.org/ecosystem/terraform) and [Sentinel](https://developer.hashicorp.com/sentinel) cover your organization's own rules. Add a secret scanner (Gitleaks, GitGuardian or GitHub secret scanning) to the infrastructure repo.

### Approved applies and logs outside the platform

- Apply to production only after human approval of the saved plan, never of a freshly generated one.
- Ship the IaC platform's audit logs and your cloud logs to your SIEM (Microsoft Sentinel, Splunk, whatever you run). HCP Terraform offers a [Splunk integration](https://developer.hashicorp.com/terraform/cloud-docs/integrations/splunk) and the audit trails API.
- Schedule drift detection. A resource changed outside the pipeline is an operational signal and sometimes a security one.

### Break-glass plan

HCP Terraform was down for about five and a half days, from Dec 9 to Dec 15. Ataccama, which had to rebuild its state on its own, shows what skipping that copy costs. **My reading:** any team that depends on a managed IaC platform needs a documented way to run Terraform without it: a regularly exported copy of state, audited break-glass identities, and a runbook rehearsed at least twice a year.

## Options, pros and cons

| Option | Pros | Cons | Impact |
|---|---|---|---|
| Stay on HCP Terraform, hardened | No migration. Sentinel, per-phase dynamic credentials, run tasks and policies already built in. HashiCorp rebuilt the infrastructure. | State, execution and trust concentrated in one vendor. Cause and scope of the access still undisclosed. Short default audit retention. | Low effort. Requires an OIDC trust review, log export and a break-glass plan. |
| Another managed platform (Spacelift, env0, Scalr) | Similar features, some with native OpenTofu support. | Same tier zero risk with a different vendor. Migration cost. | Medium. Decide through security due diligence, not headlines. |
| Your own pipeline (GitHub Actions or Azure DevOps) with state in your storage | State, keys and logs in your account. Full network and identity control. | You become the operator: locking, approvals, drift, policies and runners are on you. CI is tier zero too. | Medium to high. Fits teams with platform maturity. |
| OpenTofu with client-side state encryption | The backend never sees plaintext state. Open source project in the [CNCF](https://www.cncf.io/projects/opentofu/). Compatible with most Terraform code. | Growing feature divergence between the projects. Key management becomes critical. | Medium. Combines with any option above. |

**My reading:** switching tools does not fix much if credentials stay static and state stays full of secrets. Most of the risk reduction comes from the controls in the previous section, and they work with all four options.

## Wrapping up

The HCP Terraform incident did not expose a flaw in Terraform as a language. It exposed how much power sits wherever IaC runs. If I had to pick three actions for this week: export the audit logs before December 28, replace every static workspace credential with OIDC using exact, per-phase subjects, and get passwords out of state with write-only arguments or managed identities.

## FAQ

**Do self-managed Terraform or Terraform Enterprise users need to do anything?**
According to HashiCorp, those products were not affected by the HCP Terraform access. HashiCorp's own advice for all users still applies: a lock file with hashes, providers from official sources, and automatic upgrades on hold until HashiCorp withdraws its Dec 7 advice.

**If I already use dynamic credentials, do I need to rotate anything?**
There is no static cloud secret to rotate, but review your trust rules. Wildcard subjects and a single role for plan and apply widen what a platform-issued token can do.

**Does moving to OpenTofu solve the problem?**
Not on its own. Client-side state encryption reduces what a compromised backend exposes, but static credentials, unpinned modules and unapproved applies remain risks in any tool.

## References

- HashiCorp, [HCSEC-2026-64: Security Update Regarding HashiCorp CI Systems](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-15-2026/78844)
- HashiCorp Status, [HCP Terraform incident](https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W)
- Cloud Security Alliance, [HCP Terraform Breach: When the IaC Control Plane Holds Your Cloud Keys](https://labs.cloudsecurityalliance.org/research/csa-research-note-hcp-terraform-breach-state-credentials-202/)
- HashiCorp Discuss, [HCSEC-2026-64: Clarification on provider release security and resuming automated upgrades](https://discuss.hashicorp.com/t/hcsec-2026-64-clarification-on-provider-release-security-and-resuming-automated-upgrades/78944)
- TechTarget, [HashiCorp's sparse crisis comms erode customer trust](https://www.techtarget.com/news/hashicorps-sparse-crisis-comms-erode-customer-trust/877236/)
- Azure Verified Modules, [AVM Impact from the HCP Terraform Incident (HCSEC-2026-64)](https://azure.github.io/Azure-Verified-Modules/news/hcp-terraform-incident-hcsec-2026-64/)
- Aikido Security, [HashiCorp suspends HCP Terraform after finding unauthorized access](https://www.aikido.dev/blog/hcp-terraform-unauthorized-access)
- The Hacker News, [HashiCorp Confirms HCP Terraform Breach Impacted Customers](https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html)
- GitGuardian, [The State of Secrets Sprawl 2026](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/)
- CircleCI, [Incident report for January 4, 2023](https://circleci.com/blog/jan-4-2023-incident-report)
- Terraform, [Sensitive data in state](https://developer.hashicorp.com/terraform/language/state/sensitive-data), [Dependency lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock), [Workload identity tokens](https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/workload-identity-tokens)
- OpenTofu, [State and plan encryption](https://opentofu.org/docs/language/state/encryption)
