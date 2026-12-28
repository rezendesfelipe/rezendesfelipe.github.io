---
title: "Cloud and DevOps in 2026: what really changed and 5 bets for 2027"
description: "A look back from someone who spent the year on projects: agents leaving the pilot stage, IaC becoming a critical system, AI cost moving into FinOps. Plus the five bets that drive this blog's agenda for January and February."
pubDate: 2026-12-28
heroImage: ../../../../assets/blog/cloud-devops-2026-retrospective-en.webp
author:
  name: "Felipe Rezende"
  role: "Cloud & DevOps Architect"
  url: "https://www.linkedin.com/in/rezendesfelipe/"
category: "Cloud & DevOps"
tags: ["retrospective", "trends", "ai-agents", "finops", "iac", "devops", "platform-engineering"]
readingTime: "7 min"
translationKey: retrospective-2026-bets-2027
lang: "en"
draft: false
---

> **TL;DR**
> - Agents left the pilot stage. According to GitHub's Octoverse, 17% of pull requests started with an agent in March; by September, more than 40%.
> - IaC became a critical system. The HCP Terraform incident and the Azure Storage outage showed that pipelines and platforms are also attack surfaces and single points of failure.
> - AI cost moved into FinOps. In the State of FinOps 2026, 98% of teams say they manage AI spend.
> - My 5 bets for 2027: one identity per agent, a harness for coding agents, FinOps for AI in the request path, IaC with a verified supply chain, and resilience designed for software failure, not only physical failure.

---

> **How to read this.** It is a short piece for the holiday week. Numbers come from the primary sources linked in each section. When an idea is mine rather than the source's, I mark it as **my take**. Facts checked on December 28, 2026.

---

## What really changed in 2026

### 1. Agents left the pilot stage

The data point that best sums up the year is in [GitHub's Octoverse 2026](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/), covering October 2025 to September 2026:

| Metric | Value |
|---|---|
| PRs started by an agent | 17% in March, more than 40% in September |
| Agent started PRs in September | 110 million, about 6 times March |
| Pushes in 12 months | 17.9 billion |
| Commits (public and private) | 34.3 billion |
| GitHub Actions jobs | about 124 million per day |
| Copilot agentic feature use | 55% of monthly active users, up from 35% a year earlier |

The [Stack Overflow 2026 Developer Survey](https://stackoverflow.blog/2026/10/06/the-results-of-the-2026-developer-survey-are-here/), with more than 30,000 responses, confirms it from the other side: 66% of AI users already use coding agents, and 73% of them use AI tools every day.

The detail that matters for operations: only **20%** use AI for deploying, operating or troubleshooting production systems. Agents write a lot of code, but they still rarely touch the production path.

**My take.** In my projects, the question moved from "should we try an agent?" to "who approves what the agent opened?". The bottleneck is no longer generating code. It is reviewing, testing and governing it.

### 2. IaC became a critical system

Two December events made this clear, and I wrote about both here:

- The [HCP Terraform incident](/en/blog/en-us/2026-12-17/iac-security-after-the-hcp-terraform-incident/) showed that the platform running your `plan` and `apply` holds credentials that can change your whole cloud. An IaC pipeline is a security asset, not just a tool.
- The [December 13 Azure Storage outage](/en/blog/en-us/2026-12-23/azure-storage-outage-resilience-lessons/) showed that zones and paired regions protect you from physical failure, not from a software defect that runs on every copy.

GitHub gives the scale on the automation side: push protection ran 5.8 billion scans this year, and developers merged more than 30 million Dependabot pull requests, roughly double 2025 ([Octoverse](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)).

### 3. AI cost moved into FinOps

The FinOps Foundation's [State of FinOps 2026](https://www.linuxfoundation.org/press/state-of-finops-survey-ai-value-and-skills-top-priorities-as-finops-matures-across-technology-value-98-manage-ai-90-saas-64-licensing-48-data-center-1) settles the debate: **98%** of FinOps teams say they manage AI spend. The survey heard from 1,192 practitioners, and FinOps for AI is the top forward looking priority, according to [Finout's analysis](https://www.finout.io/blog/state-of-finops-2026-report-key-trends-insights-and-what-comes-next) of the report.

**My take.** Token cost is variable, grows with usage and does not show up in a traditional infrastructure budget. If you only read the bill at the end of the month, you find the problem too late.

---

## 5 bets for 2027

These bets combine what I saw on projects with [Gartner's top strategic technology trends for 2027](https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027), published on October 20, 2026. They drive this blog's agenda for January and February.

### Bet 1: every agent gets its own identity

Gartner lists **AI Agent Identity** among its ten trends and expects that, by 2028, 25% of enterprise security breaches will trace back to AI agent abuse, driven by unmanaged machine privileges and legacy credential practices.

| Pros | Cons |
|---|---|
| Traceability: every action has an owner | More identities to manage and review |
| Least privilege per task | IAM tooling still designed for humans and services |
| Fast revocation when something goes wrong | Upfront design and governance cost |

**Impact:** an agent sharing a pipeline token or a service key will become an audit finding.

### Bet 2: a harness for coding agents

**Agent Coding Harness** is also on Gartner's list. In practice, it is the set of tests, sandboxes, policies and reviews around the agent. Octoverse shows that new repositories with an agent configuration file logged eight times as many commits as those without one.

**Impact:** the platform team starts delivering the environment where the agent works, not only the environment where the code runs.

### Bet 3: FinOps for AI in the request path

With 98% of teams already handling AI spend, the next step is controlling cost before the call: budgets per agent, per team and per use case, enforced at the gateway, not just reported afterwards.

| Pros | Cons |
|---|---|
| Avoids bill surprises | One more component in the critical path |
| Links cost to business value | Requires tagging and an owner for every consumer |

### Bet 4: IaC with a verified supply chain

**My take**, driven by the HCP Terraform incident: in 2027, signed modules and providers, short lived credentials through OIDC and separating who plans from who applies will move from "nice to have" to the minimum checklist. Gartner's **Autonomous Exposure Remediation** points the same way: automatic remediation only works if the pipeline can be trusted.

### Bet 5: resilience against software failure

**My take**, driven by the Azure Storage outage: DR designs will need to answer "what if the defect is in every region?". That includes rehearsed failover, mapped hidden dependencies (identity, DNS, Key Vault, registry) and, in some cases, a copy outside the provider. Gartner's **Sovereign Tech** trend, which expects more than 75% of non U.S. organizations to adopt digital sovereignty strategies by 2030, reinforces this.

---

## What I still do not know

- Whether the curve of agent started PRs keeps climbing at the same pace or flattens once review becomes the bottleneck.
- How much AI spend companies can tie to business value. The surveys show that teams manage the cost, not that they can measure the return.
- Microsoft's final review of the December 13 outage, which had not been published when I checked.

---

## References

- GitHub. [Octoverse: Commits, pushes reach new highs in 2026 as developers build with agents](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/). October 28, 2026.
- Stack Overflow. [The results of the 2026 Developer Survey are here](https://stackoverflow.blog/2026/10/06/the-results-of-the-2026-developer-survey-are-here/). October 6, 2026.
- Gartner. [Gartner Identifies the Top Strategic Technology Trends for 2027](https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027). October 20, 2026.
- FinOps Foundation and Linux Foundation. [State of FinOps survey: AI value and skills top priorities](https://www.linuxfoundation.org/press/state-of-finops-survey-ai-value-and-skills-top-priorities-as-finops-matures-across-technology-value-98-manage-ai-90-saas-64-licensing-48-data-center-1).
- Finout. [State of FinOps 2026 report: key trends and insights](https://www.finout.io/blog/state-of-finops-2026-report-key-trends-insights-and-what-comes-next).

Which of these bets already shows up in your projects? And which one do you think I got wrong?
