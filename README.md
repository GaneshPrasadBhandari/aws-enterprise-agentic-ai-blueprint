# Production Agentic AI on AWS — Enterprise Master Blueprint

**Part 1: Foundation & AI Gateway** · Amazon Bedrock + Bedrock AgentCore · *Production, not a POC*

[![YouTube Part 1](https://img.shields.io/badge/YouTube-Part%201%20(Dec%2031%2C%202026)-red?logo=youtube)](https://youtu.be/ygtli-0TeOY)
[![Series intro](https://img.shields.io/badge/YouTube-Series%20intro-red?logo=youtube)](https://youtu.be/7ppbihCsKl4)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25816849.svg)](https://doi.org/10.5281/zenodo.25816849)
[![White paper](https://img.shields.io/badge/White%20paper-PDF-blue)](docs/Production-Agentic-AI-on-AWS-Part-1-Whitepaper.pdf)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
![Status: designed](https://img.shields.io/badge/status-designed%20(blueprint)-orange)

> Your company wants 10 AI agents. Do you build 10 platforms?
> This series designs **one reusable, enterprise-grade agentic AI platform on AWS** that every agent and agentic application runs on — with identity, policy, safety, audit and cost control built in once.

---

## 📌 Cite this work

Bhandari, G. P. (2026). *Production Agentic AI on AWS, Part 1: Foundation and AI Gateway* (white paper). Zenodo. https://doi.org/10.5281/zenodo.25816849

See [`CITATION.cff`](CITATION.cff).

---

## 🎬 The series

| Part | Release | Scope | Links |
|---|---|---|---|
| **Part 1** | Dec 31, 2026 | Foundation and AI gateway: landing zone, network and edge, identity, policy library, models and guardrails, a 13-check AI gateway, recovery of the foundation | [Video](https://youtu.be/ygtli-0TeOY) · [White paper](docs/Production-Agentic-AI-on-AWS-Part-1-Whitepaper.pdf) |
| **Part 2** | Jan 2027 | Running the platform: onboarding and agent lifecycle, FinOps (showback, chargeback, budgets), tool gateway and MCP server onboarding, observability, evaluation, security operations, drift alerts, CI/CD with rollback, platform recovery | Coming soon |
| **Part 3** | Feb 2027 | The first agentic application: a service operations copilot with one orchestrator and seven specialist agents, A2A and MCP, human approval | Coming soon |

Series intro (5 min): https://youtu.be/7ppbihCsKl4 · Playlist and channel: [AIInovateHub](https://www.youtube.com/@AIINOVATEHUB?sub_confirmation=1)

**Why no hands-on coding?** Coding agents and LLMs now write most of the code in hours. What they cannot decide is the architecture — and a wrong architecture costs months. This repository is the blueprint: every layer, every decision, in build order. Hand it to your team, or give it to your coding agents as the spec.

---

## 🧭 Status and honesty

Every layer here is tagged **designed** — a blueprint walkthrough, not a running system.

- All data and examples are **synthetic**.
- Rego and Cedar snippets in the video are **sketches**, not tested code.
- RTO/RPO figures are **illustrative** and must be proven by tests.
- **Nothing is certified.** Several AWS features referenced were in preview at the time of writing.

Build-status scale used across the series: `designed` → `reference code` → `code + lab evidence` → `deployed in lab`.

---

## ❓ Five questions every production request must answer

| # | Question | Answered in |
|---|---|---|
| 1 | **Who is calling?** (person, app, agent) | Part 1 — identity |
| 2 | **What may it touch?** | Part 1 — policy library + AI gateway |
| 3 | **What did it cost?** | Starts in Part 1, finished in Part 2 |
| 4 | **What did it do?** (replayable) | Starts in Part 1, finished in Part 2 |
| 5 | **Can we stop it?** | Lifecycle check in Part 1, kill switch in Part 2 |

Running example: Priya, an on-call engineer, asks the service operations copilot *"Why has the orders service been slow since 9 this morning?"* — one synthetic request followed through every layer.

---

## 🏗️ Architecture: the request path in Part 1

```mermaid
flowchart LR
    subgraph Callers
      U[People<br/>Identity Center + OIDC + MFA]
      A[Apps / external agents<br/>OAuth client credentials]
    end
    U --> E
    A --> E
    E[Edge<br/>CloudFront + WAF] --> G
    P[Private path<br/>Direct Connect / VPN → Transit Gateway<br/>→ Inspection VPC + Network Firewall] --> G
    subgraph AIP[AI platform account]
      G[AI gateway<br/>API Gateway / ALB → ECS Fargate<br/>13 checks]
      O[OPA<br/>Rego policy library]
      D[(DynamoDB<br/>quotas · budgets · lifecycle · model catalog)]
      G <--> O
      G <--> D
    end
    G -- PrivateLink --> B[Amazon Bedrock<br/>tiered models + Guardrails]
    G --> L[Decision log · metering · OpenTelemetry span]
    LZ[Landing zone underneath everything<br/>11 accounts · SCPs · tag policies · Control Tower · Terraform via pipeline + OPA]
```

### The 13 checks on every model call

```mermaid
flowchart LR
    subgraph Admit
      c1[1 WAF + rate limit] --> c2[2 Authenticate] --> c3[3 Resolve consumer, agent, user] --> c4[4 Lifecycle state] --> c5[5 Subscription]
    end
    subgraph Control
      c6[6 Quota] --> c7[7 Budget pre-check] --> c8[8 Data class] --> c9[9 Input guardrails]
    end
    subgraph RR[Route and record]
      c10[10 Trace + correlation IDs] --> c11[11 Route by tier + fallback] --> c12[12 Output guardrails] --> c13[13 Meter, decision log, span]
    end
    c5 --> c6
    c9 --> c10
```

Cheap checks run first, so bad calls fail before they cost anything. A request that tries to send restricted data to an unapproved model **stops at check 8** — the model is never called and the log names the exact rule and bundle version.

---

## 🧱 The 7 build steps of Part 1

| Step | Layer | Key design decisions | Proof to look for when built |
|---|---|---|---|
| 1. Landing zone | 0 | 11 accounts (management, log archive, security tooling, network hub, AI platform, shared services, dev, non-prod, UAT, pre-prod, prod); SCPs (region allow list, model allow list via inference profiles); 7 mandatory tags; Control Tower + Account Factory for Terraform; Terraform in a pipeline with OPA and OIDC federation (no stored keys). **Activate cost allocation tags on day one — activation is not retroactive.** | Plan showing OUs, SCPs, tag policies |
| 2. Network & edge | 1 | Public ingress via CloudFront + WAF; private ingress via Direct Connect (VPN in lab) → Transit Gateway → inspection VPC with Network Firewall; PrivateLink/VPC endpoints for Bedrock, Secrets Manager, KMS, S3, DynamoDB; **deny-by-default egress** with a domain allow list (including third-party MCP servers) | Edge in front of the gateway; unapproved destination blocked |
| 3. Identity | 2 | Four callers: human, consumer, agent (AgentCore workload identity), pipeline; **agents act *for* a user, never *as* the user** (OAuth 2.0 Token Exchange, RFC 8693); API keys never the only factor | OAuth client, agent identity, traceable on-behalf-of exchange |
| 4. Policy library | — | One policy plane, six enforcement points; eight Rego fragments (`lib.identity`, `lib.tags`, `lib.region`, `lib.dataclass`, `lib.budget`, `lib.pii`, `lib.time_window`, `lib.retry`); Cedar at the tool gateway; signed OPA bundles; a decision ID for every decision | Fragments with `opa test`; Cedar tool policy |
| 5. Models & guardrails | 4 | Capability tiers (small/mid/frontier), not model names; inference profile per team/product/env with cost tags; Bedrock Guardrails in and out; fallback to same-tier model, then human queue; circuit breaker; max 5 retries; pinned versions | Tiered routing, working fallback, blocking guardrail |
| 6. AI gateway | 3 | 13 checks; API Gateway/ALB + ECS Fargate + OPA + DynamoDB; fail-closed on writes; second gateway (tool gateway, Cedar) for MCP/API tools | Request chain passing, decision logs, one denied call |
| 7. Recovery | — | Static stability: use data-plane actions only; second region pre-built (Terraform state replicated, second network hub, Route 53 ARC routing controls, replicated Identity Center, KMS multi-Region keys, replicated log archive) | Game day: fail over, measure, fail back |

### Five design rules

1. **One policy plane, several enforcement points.** Rules written once, enforced where the decision is visible.
2. **Retrieval is a governed tool.** Knowledge is not a side door.
3. **Agents decide, services enforce.** A rule that must hold every time cannot depend on a model.
4. **Tiers, not model names.** Swap models in the catalog; no agent changes.
5. **Fail closed on writes.** Reads degrade safely; writes never run on a guess.

### Three proofs that the front door works

1. An unauthorized request is denied at **authenticate** (check 2).
2. A request for a model the product isn't entitled to is rejected at **subscription** (check 5).
3. One allowed request can be traced from edge to model by its **correlation ID**, with its decision log beside it.

---

## 🔁 Azure → AWS mapping (closest equivalents)

| Job | Azure | AWS |
|---|---|---|
| Governance | Management groups + Azure Policy | Organizations + Control Tower + SCPs |
| Hub network | Azure Firewall hub | Transit Gateway + Network Firewall |
| Edge | Front Door + WAF | CloudFront + WAF |
| Identity | Entra ID + managed identities | IAM Identity Center + OIDC IdP + AgentCore Identity |
| Models | Microsoft Foundry | Amazon Bedrock |
| Content safety | Azure AI Content Safety | Bedrock Guardrails |
| Secrets | Key Vault | Secrets Manager + KMS |
| Runtime | Container Apps | ECS on Fargate |
| State | Cosmos DB + Redis | DynamoDB (+ ElastiCache) |
| Monitoring | Azure Monitor + Defender | CloudWatch + GuardDuty + Security Hub |
| AI gateway | API Management | Composed: API Gateway/ALB + ECS + OPA |

Companion Azure video: [Building Production Agentic AI on Azure (Not a POC)](https://www.youtube.com/watch?v=1rsod-Gswiw)

---

## 📂 Repository contents

```
.
├── README.md                     ← this blueprint summary
├── CITATION.cff                  ← how to cite
├── LICENSE                       ← CC BY 4.0
└── docs/
    ├── Production-Agentic-AI-on-AWS-Part-1-Whitepaper.pdf
    └── video-chapters.md         ← Part 1 chapter timestamps
```

Part 2 and Part 3 material will be added to this repository as they are released.

---

## 🌐 Open standards at the seams

MCP · A2A · OpenTelemetry (GenAI conventions) · OIDC / OAuth 2.0 · RFC 8693 token exchange · Rego (OPA) · Cedar · FOCUS. Cloud and model agnostic by design; AWS is the adapter shown.

---

## 👤 Author

**Ganesh Prasad Bhandari** — AI Solution Architect, Tata Consultancy Services (TCS) · Founder, AIInovateHub and the AI Vanguard newsletter

- ▶️ YouTube: [@AIINOVATEHUB](https://www.youtube.com/@AIINOVATEHUB?sub_confirmation=1)
- 💼 LinkedIn: [ganesh-prasad-bhandari-b165b9187](https://www.linkedin.com/in/ganesh-prasad-bhandari-b165b9187/)
- 🔬 ORCID: [0009-0002-7308-4279](https://orcid.org/0009-0002-7308-4279)
- 🌐 Portfolio: [ganesh-prasad-bhandari-yzff259.gamma.site](https://ganesh-prasad-bhandari-yzff259.gamma.site/)

⭐ If this blueprint helps your team, star the repo and subscribe for Part 2.

---

## ⚠️ Disclaimer

This is an independent architecture blueprint for education. The views are the author's own and do not represent his employer. It is a design, not a deployed system, and is not certified. Verify service availability, pricing and regional support before building.
