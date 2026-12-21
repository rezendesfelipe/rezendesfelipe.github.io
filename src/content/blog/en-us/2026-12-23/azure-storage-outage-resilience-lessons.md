---
title: "The December 13 Azure Storage outage: what it changes in your resilience design"
description: "What Microsoft confirmed about the Azure Storage outage and the West Europe DNS failure, why zones and paired regions were not enough, and what to review in your architecture."
pubDate: 2026-12-23
heroImage: ../../../../assets/blog/azure-storage-outage-resilience-en.webp
author:
  name: "Felipe Rezende"
  role: "Cloud & DevOps Architect"
  url: "https://www.linkedin.com/in/rezendesfelipe/"
category: "Cloud & DevOps"
tags: ["azure", "resilience", "disaster-recovery", "azure-storage", "sre", "well-architected", "incidents"]
readingTime: "11 min"
translationKey: azure-storage-outage-resilience
lang: "en"
draft: false
---

> **TL;DR**
> - On Sunday, December 13, 2026, at 17:20 UTC, part of the Azure Storage infrastructure stopped serving data across multiple public regions. By 04:30 UTC on December 14, more than 99.9% of the data was reachable again; full recovery came at 11:55 UTC. That is more than 11 hours of broad impact and 18 hours 35 minutes until the last server returned.
> - Preliminary cause, according to Microsoft: a latent defect in the Host Agent, the process that manages each server's health, triggered by an internal, authorized security scan. No attack, no data loss.
> - Independent counts from the status page reached 58 regions with Storage warnings, including whole pairs such as West Europe and North Europe. Physical redundancy does not protect you from a software fault shared by every copy.
> - The next day, Azure DNS in West Europe failed for five hours and affected Entra ID, managed identities and Front Door. Your app may run in another region and still depend on that.
> - What to do: Service Health alerts, an inventory of hidden dependencies (Key Vault, identity, DNS, registry, pipeline), retries with timeouts, secondary reads with RA-GZRS and a failover you have already tested.

---

> **How to read this article.** The facts come from the preliminary Post Incident Review (PIR) Microsoft published on the [Azure status history](https://azure.status.microsoft/en-us/status/history/) page and from official documentation. Numbers that are not Microsoft's carry their source and a caveat. When an idea is mine rather than the source's, I flag it as **my take**. The code is simplified to explain the design: adapt names, versions and permissions to your environment and test in dev first. Facts checked on December 21, 2026. Microsoft's final review has not been published yet.

---

## What happened

The incident's tracking ID is **YG6T-SK8**. The timeline below comes from the preliminary PIR, in UTC.

| Time (UTC) | What Microsoft reported |
|---|---|
| Dec 13, 17:20 | Impact begins: storage nodes fail in multiple regions. |
| 17:25 to 17:31 | First alert; storage on-call engaged. |
| 18:25 | The internal security scan that triggered the defect ends. |
| 18:43 to 19:20 | Storage deployments paused in every region, then across all standard deployment systems. |
| 19:15 | Suspected Host Agent failure mechanism identified. |
| 20:11 | Recovery procedure validated on a few servers. |
| 23:46 | About one third of nodes recovered; automation scaled up. |
| Dec 14, 02:28 | About 97.8% of nodes recovered. |
| 04:30 | More than 99.9% of unavailable data reachable again. |
| 11:55 | 100% of affected storage available. |

### The cause, as the report puts it

The Host Agent decides whether a server is healthy. A latent defect made the agent stop on some servers. By design, the platform takes a server whose agent died out of service until it is verified healthy, so it does not serve data from a machine the control plane no longer trusts. The trigger was an internal, authorized security scan that ended around 18:25. Microsoft says it found no malicious activity and that data durability was never at risk.

Recovery ran in controlled batches to avoid taking more copies of data offline at once. The report itself acknowledges that scaling recovery took longer than it should have.

### Who felt it

The PIR names Azure SQL Database, Virtual Machines, Cosmos DB, Key Vault and Microsoft Fabric, "among others". Coverage such as [Cyber Security News](https://cybersecuritynews.com/microsoft-scan-triggered-azure-outage/) also lists AKS. An [analysis published on December 14](https://vonng.com/en/cloud/azure-failure/) recorded Azure DevOps reporting degraded Artifacts across all geographies at 19:12 UTC and existing VMs stuck at the boot screen.

Outside Azure, the airline IndiGo cancelled more than 250 flights, according to [Digital Trends](https://www.digitaltrends.com/computing/microsoft-azure-down-impacting-over-250-flights-and-multiple-services-in-over-37-regions/). Other sources tie the problem to one of the airline's systems providers, and Microsoft has not commented. Treat that link as reported, not confirmed.

### How many regions

Microsoft only says "multiple regions". The numbers going around are third-party counts taken from the status page:

- [P.K. Sharma](https://www.pk-sharma.com/briefing/azure-storage-outage-58-regions-38-paired-regions-also-flagged) counted 58 regions with Storage Accounts at "Warning" at 22:15 UTC on December 13. In 38 of them, the paired region carried the same mark. Microsoft's RSS feed, 15 minutes later, listed only 37 regions.
- The [December 14 analysis](https://vonng.com/en/cloud/azure-failure/) reached the same 58, out of 64 public regions, and highlighted West Europe and North Europe, a classic disaster recovery pair, flagged at the same time.

The caveat matters: "Warning" does not say how much of each region was affected or that your account went down. The right place to find out is Service Health in your own subscriptions.

### Same week, two more incidents

- **West Europe DNS (JR7S-M18), December 14, 10:55 to 16:00 UTC.** Azure DNS resolver nodes became unhealthy and dropped queries, including for Private DNS zones. Microsoft lists Entra ID, managed identities, Front Door, Databricks and Microsoft Graph among the affected services. Some dependent services failed over to North Europe at 11:52. Microsoft 365 attributed the Teams, SharePoint and OneDrive problems in the same window to Front Door routing in West Europe.
- **Microsoft 365 sign-in, December 17.** Reports of repeated login prompts and HTTP 503 errors, according to [Ajit Singh's weekly digest](https://singhajit.com/dev-weekly/2026/dec-14-20/azure-outage-node-json-parse-kubernetes-138/), which cites TechCrunch and Anadolu.

### What is still unknown

- Which part of the scan made the Host Agent stop.
- The official list of regions and the share of affected accounts in each.
- Whether the permanent fix, expected by April 2027, changes the "take the server offline" behavior when the agent fails.
- The additional contributing factors behind the DNS incident, which Microsoft says it is still investigating.

## Why zones and paired regions were not enough

Almost every cloud resilience design starts from one assumption: failures are independent. A disk dies, a rack loses power, a datacenter floods. That is what three local copies, three availability zones and a paired region hundreds of kilometers away are for.

The December 13 incident broke that assumption. The defect lived in **software** running on every server, in every region. When the trigger arrived, every copy was exposed to the same bug at the same time. Reliability engineering calls this a **common-mode failure**.

It is not the first one. In October 2025, a race condition in DynamoDB's DNS automation left the regional endpoint record in us-east-1 empty, and the failure spread to EC2, Lambda and Fargate. [AWS's official summary](https://aws.amazon.com/message/101925/) describes the same pattern: a shared, automated component, a latent defect and a cascade.

The bill is well known too. In the Uptime Institute's [Annual Outage Analysis 2026](https://www.businesswire.com/news/home/20260513289344/en/Uptime-Announces-Annual-Outage-Analysis-Report-2026), 57% of respondents said their latest major outage cost more than US$100,000, and 1 in 5 went above US$1 million. Over nine years of tracking, about two thirds of public outages came from third-party providers: cloud, internet, telecom and colocation.

**My take:** zones and regions are still worth it. They handle most failures, which are physical and local. What changes is the expectation. RA-GZRS is not a guarantee against a platform bug, and your plan has to say what happens when both ends of the pair are unhealthy.

## The dependencies you did not draw

The storage incident took down services nobody calls "storage". The DNS incident took down identity in a region your app might not even run in. In a typical Azure estate, the chain looks roughly like this:

| Dependency | Why it depends on what failed | What usually breaks |
|---|---|---|
| VM and AKS disks | Managed disks live in Azure Storage | VMs that will not boot, pods stuck in `ContainerCreating` |
| Key Vault | Listed among the affected services in the PIR | Apps that fetch a secret on every request stop responding |
| Managed identity and Entra ID | Name resolution and token issuance | `ManagedIdentityCredential` failures, cascading 401s |
| Private DNS zones | Regional Azure resolver | Private endpoints that "disappear" for the application |
| Container Registry | Image layers live in storage | Rollouts and autoscaling unable to pull images |
| Azure DevOps and Artifacts | Also run on the platform | You cannot ship the fix during the incident |

The last row is the one that worries me most with clients. **My take:** if your only path to production depends on the same provider that is down, you have no change path during the incident. Keep an emergency runbook that works without your main pipeline.

## What to do now

### 1. Find out whether you were affected

Open **Service Health > Health history** in your subscriptions and look for YG6T-SK8 and JR7S-M18. Across many subscriptions, an Azure Resource Graph query helps. It starts from the [official samples](https://learn.microsoft.com/en-us/azure/service-health/resource-graph-samples) and swaps the active-status filter for the tracking ID:

```kusto
ServiceHealthResources
| where type =~ 'Microsoft.ResourceHealth/events'
| extend trackingId = tostring(properties.TrackingId),
         title = tostring(properties.Title),
         status = tostring(properties.Status)
| where trackingId in ('YG6T-SK8', 'JR7S-M18')
| project subscriptionId, trackingId, title, status
```

If the query comes back empty, confirm in the portal before concluding there was no impact. With the time window in hand, cross-check your logs and record the real downtime of each system. That number feeds your SLA credit request and your next conversation about the resilience budget.

### 2. Put a Service Health alert on every subscription

The PIR recommends it to customers. In Bicep, an activity log alert for service incidents looks like this (the action group already exists and routes to your on-call channel):

```bicep
param actionGroupId string

resource serviceHealthAlert 'Microsoft.Insights/activityLogAlerts@2020-10-01' = {
  name: 'service-health-incidents-alert'
  location: 'Global'
  properties: {
    enabled: true
    scopes: [
      subscription().id
    ]
    condition: {
      allOf: [
        {
          field: 'category'
          equals: 'ServiceHealth'
        }
        {
          field: 'properties.incidentType'
          equals: 'Incident'
        }
      ]
    }
    actions: {
      actionGroups: [
        {
          actionGroupId: actionGroupId
        }
      ]
    }
  }
}
```

At scale, roll it out with an Azure Policy `deployIfNotExists` assignment on the management group, so every new subscription is born with the alert.

### 3. Inventory your redundancy

How many storage accounts do you have on LRS, in a single region, holding something the business calls critical?

```kusto
Resources
| where type =~ 'microsoft.storage/storageaccounts'
| extend sku = tostring(sku.name)
| summarize accounts = count() by location, sku
| order by accounts desc
```

Cross the result with your list of critical systems. The [Azure Storage disaster recovery guidance](https://learn.microsoft.com/en-us/azure/storage/common/storage-disaster-recovery-guidance) recommends RA-GZRS for maximum availability and durability.

### 4. Read from the secondary when the primary fails

With RA-GRS or RA-GZRS, the account has a read-only secondary endpoint with a `-secondary` suffix in its name. The script below tries to read a blob from the primary with retries and growing waits and, if the primary does not respond, reads from the secondary. It uses the Azure CLI with `--auth-mode login`, so the identity running it needs the Storage Blob Data Reader role on the account.

```bash
#!/usr/bin/env bash
# Reads a blob from the primary and, if it fails, from the secondary (RA-GRS or RA-GZRS)
set -euo pipefail

ACCOUNT="myaccount"
CONTAINER="config"
BLOB="app.json"
TARGET="./app.json"

# Endpoints built from the naming convention, without calling ARM:
# during an incident, the control plane may be slow too
PRIMARY="https://${ACCOUNT}.blob.core.windows.net/"
SECONDARY="https://${ACCOUNT}-secondary.blob.core.windows.net/"

download() {
  local endpoint="$1"
  local wait=1
  local attempt
  for attempt in 1 2 3 4 5; do
    if az storage blob download \
        --blob-endpoint "$endpoint" \
        --container-name "$CONTAINER" \
        --name "$BLOB" \
        --file "$TARGET" \
        --auth-mode login \
        --timeout 30 \
        --only-show-errors > /dev/null; then
      return 0
    fi
    echo "Attempt ${attempt} failed on ${endpoint}; retrying in ${wait}s" >&2
    sleep "$wait"
    wait=$(( wait * 2 > 30 ? 30 : wait * 2 ))
  done
  return 1
}

if download "$PRIMARY"; then
  echo "Read from the primary"
elif download "$SECONDARY"; then
  echo "Primary unavailable: read from the secondary (data may be stale)" >&2
else
  echo "Primary and secondary both unavailable" >&2
  exit 1
fi
```

Three caveats. The secondary is updated asynchronously, so whoever consumes the file has to accept slightly stale data. Writes stay unavailable until the primary returns or you fail over. And `--auth-mode login` depends on an Entra ID token: if identity is impaired too, as in the December 14 DNS incident, the script fails on both ends. For critical jobs, run it with a managed identity from an environment you know stays up.

### 5. Test failover before you need it

Microsoft's documentation is explicit: **do not rely on Microsoft-managed failover**, and use customer-managed failover to build and test your plan. Before any unplanned failover, check the Last Sync Time, because anything written after it may be lost:

```bash
az storage account show \
  --name myaccount \
  --resource-group rg-data-prod \
  --expand geoReplicationStats \
  --query geoReplicationStats.lastSyncTime -o tsv
```

```bash
# Unplanned failover: accept losing what was written after the Last Sync Time
az storage account failover \
  --name myaccount \
  --resource-group rg-data-prod
```

After an unplanned failover, the account becomes LRS in the new region and the old copy is deleted. Turning geo-redundancy back on is manual and has a cost. On December 13 there was one more problem: according to P.K. Sharma, Microsoft's early messages warned that some secondary regions were also impaired and that failover might not improve availability. **My take:** your runbook needs a "check the health of the target region" step before the failover button.

### 6. Cut synchronous dependencies on identity and secrets

- Load Key Vault secrets at startup and keep them cached with periodic refresh. If the refresh fails, keep the current value and raise an alert instead of taking the application down.
- Reuse Azure Identity credential instances. They cache tokens in memory, which buys some headroom when Entra ID is slow.
- For container images, consider Container Registry geo-replication (Premium tier) and keep base images already present on the nodes.

### 7. Rehearse an outage with no attacker

Run a tabletop exercise with the real scenario: storage unavailable across multiple regions for 11 hours, with no security incident involved. Questions worth the meeting:

- Who decides on failover, and with what information?
- How do you talk to customers if your status page also runs on Azure?
- How do you ship a fix if the pipeline is down?
- Which system can go read-only, and which needs writes at any cost?

Tools such as [Azure Chaos Studio](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-overview) help you move off paper and test failures in a controlled way.

## Options, pros and cons

| Option | Pros | Cons | Impact |
|---|---|---|---|
| ZRS in the primary region | Synchronous, no data loss on zone failure. Moderate cost. | No protection against regional failure or platform defects. | Low effort. A good default for almost everything. |
| RA-GZRS with secondary reads | Reads keep working during a regional failure. Failover under your control. | Asynchronous replication, possible data loss. Writes stop until failover. Both sides can fail together, as on December 13. | Medium. Requires secondary-aware code and a tested failover. |
| Active-active across two regions | Shortest recovery time. No failover "button". | Double the cost or more. Data consistency becomes an architecture problem. | High. Makes sense where hours of downtime are expensive. |
| Exit path to another cloud or your own infrastructure | The only real protection against a provider's common-mode failure. | Two platforms to run, duplicated identity and network, risk of doing neither well. | Very high. Start small: a readable backup outside Azure and a static contingency page. |
| Accept the risk and document it | No new cost. A conscious decision. | The business has to agree to hours of downtime. | Low, as long as the decision is written down and approved. |

**My take:** for most companies I work with, the answer is not multicloud. It is ZRS by default, RA-GZRS where the data is critical, identity and secret dependencies handled, a rehearsed failover and a minimal route outside the provider for backups and communication.

## Wrapping up

The December 13 outage was neither an attack nor a physical disaster. It was a software defect exposed by an internal routine and amplified by the platform's own uniformity. If I had to pick three actions for this week, they would be: check in Service Health how long each of your systems was down, create the Service Health alert in every subscription and schedule your first storage failover test before the end of January.

## FAQ

**Did Microsoft lose data?**
According to the preliminary PIR, no. Durability was not at risk, and failed requests could be retried once the servers came back.

**Was it a hack?**
No, according to Microsoft. The trigger was an internal, authorized security scan that hit a defect in the Host Agent. The company says it found no malicious activity or unauthorized access.

**Am I entitled to an SLA credit?**
It depends on the service, your configuration and the downtime you measured. Gather the impact from Service Health and your logs, and file the request through support within the window set in the service's SLA terms.

**Would GZRS have saved me?**
Not necessarily. Third-party counts from the status page show dozens of region pairs flagged at the same time. With RA-GZRS, secondary reads can help if the secondary is healthy. Failover only helps if the target region is fine.

## References

- Microsoft, [Azure status history](https://azure.status.microsoft/en-us/status/history/) (preliminary PIR YG6T-SK8 and incident JR7S-M18)
- Microsoft Learn, [Azure storage disaster recovery planning and failover](https://learn.microsoft.com/en-us/azure/storage/common/storage-disaster-recovery-guidance)
- Microsoft Learn, [Resource Graph sample queries for Azure Service Health](https://learn.microsoft.com/en-us/azure/service-health/resource-graph-samples)
- Microsoft Learn, [Azure Chaos Studio](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-overview)
- AWS, [Summary of the Amazon DynamoDB Service Disruption in the Northern Virginia (US-EAST-1) Region](https://aws.amazon.com/message/101925/)
- Uptime Institute, [Annual Outage Analysis Report 2026](https://www.businesswire.com/news/home/20260513289344/en/Uptime-Announces-Annual-Outage-Analysis-Report-2026)
- Cyber Security News, [Microsoft's Own Security Scan Triggered Major Azure Outage Across Multiple Regions](https://cybersecuritynews.com/microsoft-scan-triggered-azure-outage/)
- P.K. Sharma, [Azure storage outage mitigated: what Microsoft says happened](https://www.pk-sharma.com/briefing/azure-storage-outage-58-regions-38-paired-regions-also-flagged)
- Vonng, [Microsoft Azure Global Outage: Storage Host Agent Crash Hits 90% of Regions](https://vonng.com/en/cloud/azure-failure/)
- Digital Trends, [Microsoft's Azure cloud stumbled across six continents overnight](https://www.digitaltrends.com/computing/microsoft-azure-down-impacting-over-250-flights-and-multiple-services-in-over-37-regions/)
- Ajit Singh, [Dev Weekly Dec 14-20, 2026](https://singhajit.com/dev-weekly/2026/dec-14-20/azure-outage-node-json-parse-kubernetes-138/)
