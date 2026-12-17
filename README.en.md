# AWS Architect Utils

[🇧🇷 Português](README.md) | 🇺🇸 English

An AWS architecture expert packaged as a **Power** for [Kiro](https://kiro.dev). It adds pricing estimates, Well-Architected reviews, Architecture Decision Records (ADRs), draw.io diagrams, security assessments, cost optimization, and migration planning to your Kiro sessions. You just talk about AWS in plain language and the right capability kicks in.

## Table of contents

- [What is a Power?](#what-is-a-power)
- [What you get](#what-you-get)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Verify the installation](#verify-the-installation)
- [Your first prompt](#your-first-prompt)
- [How activation works](#how-activation-works)
- [Skills in detail](#skills-in-detail)
- [Combining skills: example workflows](#combining-skills-example-workflows)
- [Good to know (limitations)](#good-to-know-limitations)
- [Repository structure](#repository-structure)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)
- [License and author](#license-and-author)

## What is a Power?

A Power is an installable package that teaches Kiro how to do a specific job. It bundles up to three things:

| Piece | What it is | In this Power |
|---|---|---|
| **Skills** | Markdown instructions (`SKILL.md`) that describe *how* to carry out a task step by step | 12 AWS architecture skills |
| **MCP servers** | External tools Kiro can call (APIs, calculators, data sources) | 2 AWS pricing servers |
| **Manifest** | Metadata used for discovery (`plugin.json`) | Name, version, keywords, license |

In practice: instead of writing a long prompt like "act as an AWS Solutions Architect, follow the Well-Architected Framework, evaluate the 6 pillars, prioritize findings...", you install this Power and just say **"do a Well-Architected review of my architecture"**. Kiro loads the matching skill and follows a consistent, structured process.

## What you get

**MCP servers (tools Kiro can call)**

| Server | What it provides |
|---|---|
| `aws-pricing-calculator` | Builds AWS Pricing Calculator estimates and exports a shareable `calculator.aws` link |
| `aws-pricing-api` | Official unit prices from the AWS Price List API, used by `cost-optimization-audit` to cite prices with source and date |

**Skills (the tasks Kiro can perform)**

| Skill | What it does |
|---|---|
| `wa-review` | Full Well-Architected review across all 6 pillars with prioritized findings |
| `cost-optimization-audit` | Identifies waste, right-sizing opportunities, and pricing model improvements (Reserved Instances, Savings Plans, Spot) |
| `pricing-estimate` | Builds a multi-service cost estimate and generates a shareable `calculator.aws` link |
| `architecture-decision-record` | Generates ADRs aligned with Well-Architected: context, options evaluated, trade-offs |
| `security-assessment` | Security posture assessment against the WA Security pillar (identity, detection, data protection, incident response) |
| `reliability-improvement-plan` | Finds single points of failure (SPOFs), assesses RTO/RPO and DR, produces a phased remediation plan |
| `performance-efficiency` | Evaluates compute selection, caching, scaling, and data efficiency |
| `migration-readiness` | Assesses migration readiness using the 7 Rs (rehost, replatform, refactor, ...) |
| `sustainability-optimization` | Reduces carbon footprint through resource efficiency, Graviton, and managed services |
| `aws-architecture-diagram` | Generates `.drawio` diagrams with official AWS icons plus a companion markdown guide |
| `well-architected-principles` | Core Well-Architected principles applied to any architecture review or design |
| `wa-guardrails` | Generates preventive and detective controls (AWS Config rules, SCPs, alarms, IaC checks) to keep a workload aligned with Well-Architected |

## Prerequisites

| Requirement | Used by | Notes |
|---|---|---|
| [Kiro IDE](https://kiro.dev) | Everything | Powers are a Kiro feature |
| **Node.js + npx** | `aws-pricing-calculator` | Download at [nodejs.org](https://nodejs.org) |
| **Python + uv/uvx** | `aws-pricing-api` (`cost-optimization-audit`) | Install: `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| **AWS credentials** | `aws-pricing-api` (`cost-optimization-audit`) | `~/.aws/credentials` or environment variables. Minimum permissions: `pricing:*` (covers `GetProducts`, `DescribeServices`, `ListPriceLists`, `GetPriceListFileUrl`) |
| **Playwright + Chromium** (optional) | `pricing-estimate` | Needed only to read the AWS-computed cost (`get_estimate_cost`). Kiro shows the install commands and asks before running them |
| [draw.io](https://www.drawio.com) (optional) | `aws-architecture-diagram` | Needed only to open/edit/export the generated `.drawio` files. The desktop app or the web version both work |

> The skills that do not use pricing (reviews, ADRs, security, etc.) work from the information you give Kiro. They do not scan your AWS account.

## Installation

### Kiro IDE (recommended)

1. Open Kiro IDE
2. Open the **Powers** panel
3. Click **Add Custom Power**
4. Select **Import power from GitHub**
5. Enter: `https://github.com/gaioso-blog/aws-architect-utils`
6. Click **Install**

### Manual (local directory)

```bash
git clone https://github.com/gaioso-blog/aws-architect-utils ~/Documents/powers/aws-architect-utils
```

Then in Kiro IDE: Powers panel → **Add Custom Power** → **Local Directory** → select the cloned folder.

## Verify the installation

1. In the Powers panel, confirm that **aws-architect-utils** is listed as installed.
2. Check the MCP servers `aws-pricing-calculator` and `aws-pricing-api` in Kiro's MCP Server view. They should show as connected (the first run may take a moment while `npx`/`uvx` download the packages).
3. Confirm your AWS credentials work:

```bash
aws sts get-caller-identity
```

4. Try a quick prompt (next section).

If something fails, see [Troubleshooting](#troubleshooting).

## Your first prompt

Open a chat in Kiro and type, for example:

```
How much would a serverless API with 10M requests/month cost on AWS? Give me a calculator link.
```

What to expect:

1. Kiro recognizes the intent and loads the `pricing-estimate` skill.
2. It asks you for what it needs (for example, **region** and usage profile). It never assumes a region.
3. It queries the pricing tools, builds the estimate, and returns a shareable `calculator.aws` link.

## How activation works

You don't need to call skills by name or use special commands. Each skill has a description with a "Use when..." trigger, and Kiro matches it against your message:

| You say... | Skill that activates |
|---|---|
| "estimate the cost of a serverless API" | `pricing-estimate` |
| "do a Well-Architected review" | `wa-review` |
| "create a draw.io diagram" | `aws-architecture-diagram` |
| "assess my AWS security posture" | `security-assessment` |

The keywords in `plugin.json` (`aws`, `well-architected`, `pricing-estimate`, `aws-architecture-diagram`, `cost-optimization`, `cloud-migration`, `security-assessment`) are used for **discovery and search** in the Powers directory, not for chat activation.

**Tip:** the more context you provide (services used, region, traffic, availability requirements, budget), the better the result. If something is missing, Kiro will ask.

## Skills in detail

### `wa-review`: Well-Architected review
Evaluates the workload across the 6 pillars (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability) and produces a structured report with prioritized findings and recommendations.
> "Do a Well-Architected review of my architecture: Lambda + API Gateway + DynamoDB, single-AZ"

### `cost-optimization-audit`: cost audit
Looks for waste, over-provisioned resources, and better pricing models (Reserved Instances, Savings Plans, Spot). It looks up unit prices in the AWS Price List API instead of quoting them from memory. Spot and Savings Plans rates are not in that API and are shown as estimates.
> "Audit my AWS costs and find savings opportunities"

### `pricing-estimate`: estimate with a shareable link
Builds an AWS Pricing Calculator estimate for one or more services, with support for multi-region and grouped items. Returns a `calculator.aws` link you can open, edit, and share. Dollar amounts appear only when you ask for them: Kiro then reads the cost computed by AWS itself (requires Playwright + Chromium).
> "Estimate an architecture with 2 t3.large EC2 instances, an RDS PostgreSQL Multi-AZ, and 500 GB of S3 in us-east-1"

### `architecture-decision-record`: ADRs
Documents a decision with context, options evaluated, trade-offs, and impact on the Well-Architected pillars.
> "Create an ADR comparing Aurora Serverless v2 vs RDS Multi-AZ PostgreSQL"

### `aws-architecture-diagram`: diagrams
Generates a `.drawio` file with official AWS icons, group boundaries, and labeled edges. It also writes a companion markdown guide with the same name (for example `serverless-api.drawio` + `serverless-api.md`) describing the flow, services, and design decisions. It supports technical and non-technical audience modes, and 3D/isometric diagrams on request.
> "Create a draw.io diagram for a serverless e-commerce backend"

### `security-assessment`: security
Covers identity and access, detection, infrastructure protection, data protection, and incident response.
> "Assess the security posture of my AWS environment"

### `reliability-improvement-plan`: reliability
Identifies single points of failure, evaluates recovery capability, and defines a phased plan with RTO/RPO targets.
> "Find the SPOFs in my architecture and propose a DR plan"

### `performance-efficiency`: performance
Reviews resource selection, caching, scaling, and monitoring.
> "My API has high latency, what can I optimize?"

### `migration-readiness`: migration
Assesses dependencies, risks, and the best migration strategy (7 Rs), then proposes a plan.
> "Assess readiness to migrate our on-prem Java monolith to AWS"

### `sustainability-optimization`: sustainability
Identifies ways to reduce environmental impact (right-sizing, Graviton, managed services, utilization).
> "How can I reduce the carbon footprint of this workload?"

### `well-architected-principles`: principles
Not usually called on its own. It provides the Well-Architected foundation that the other skills apply during reviews and designs.

### `wa-guardrails`: guardrails
Turns the findings of a review into ongoing controls: IaC checks in CI (CDK Aspects, cfn-guard, OPA), AWS Config rules, SCPs, and alarms. Each control cites the Well-Architected best practice it enforces and is labeled preventive or detective. The skill recommends starting in warn mode before blocking.
> "Generate guardrails to prevent unencrypted S3 buckets and databases without Multi-AZ in my Terraform project"

## Combining skills: example workflows

**Design a new system**
1. "Create a draw.io diagram for ..." → visual architecture
2. "Do a Well-Architected review of this architecture" → findings
3. "Create an ADR comparing X vs Y" → document the key decision
4. "Estimate the cost with a calculator link" → budget

**Reduce costs**
1. "Audit my AWS costs and find savings opportunities"
2. "Now generate a before/after estimate with a shareable link showing the savings"

**Plan a migration**
1. "Assess readiness to migrate ..."
2. "Create an ADR for the chosen strategy"
3. "Estimate the cost of the target environment on AWS"

## Good to know (limitations)

- Reviews and audits are based on **what you describe** (or what is in your project). Kiro does not read your AWS account.
- Estimates are approximations of usage. Validate the final numbers in the AWS Pricing Calculator and with your usage data.
- Results are **recommendations** and do not replace a formal Well-Architected review with the AWS Well-Architected Tool or a certified architect.
- The first MCP run can be slow because `npx` and `uvx` download packages.

## Repository structure

```
aws-architect-utils/
├── plugin.json                              # Power manifest, keywords, author, license
├── mcp.json                                 # MCP server configuration
├── LICENSE                                  # MIT License
├── THIRD_PARTY_NOTICES.md                   # Provenance and licenses of third-party material
├── README.md                                # Documentation (Português)
├── README.en.md                             # Documentation (English), this file
└── skills/
    ├── wa-review/SKILL.md
    ├── cost-optimization-audit/SKILL.md
    ├── pricing-estimate/SKILL.md
    ├── architecture-decision-record/SKILL.md
    ├── security-assessment/SKILL.md
    ├── reliability-improvement-plan/SKILL.md
    ├── performance-efficiency/SKILL.md
    ├── migration-readiness/SKILL.md
    ├── sustainability-optimization/SKILL.md
    ├── well-architected-principles/SKILL.md
    ├── wa-guardrails/SKILL.md
    └── aws-architecture-diagram/
        ├── SKILL.md
        └── references/                      # AWS icon reference files for draw.io
            ├── aws-icons-compute.md
            ├── aws-icons-database.md
            ├── aws-icons-integration.md
            ├── aws-icons-networking.md
            ├── aws-icons-storage.md
            ├── aws-icons-security.md
            ├── aws-icons-analytics-ml.md
            ├── aws-icons-iot-migration-devtools.md
            ├── aws-icons-common.md
            ├── aws-icons-3d.md
            └── aws-icons-allied-telesis.md
```

## Troubleshooting

**`npx: command not found`**
Node.js is not installed or not in PATH. Install it from [nodejs.org](https://nodejs.org) and make sure `npx` is accessible from your terminal.

**`uvx: command not found`**
The `uv` package manager is not installed. Run:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
Then restart your terminal so `uvx` is available in PATH.

**Pricing MCP returns errors or no data**
The `aws-pricing-api` MCP requires valid AWS credentials. Verify with:
```bash
aws sts get-caller-identity
```
If it fails, configure credentials via `aws configure` or set the `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` environment variables. Minimum required permissions: `pricing:GetProducts` and `pricing:DescribeServices`.

**The skill doesn't activate**
Describe the task more explicitly, using words from the table in [How activation works](#how-activation-works) (for example "Well-Architected review", "estimate cost", "draw.io diagram"). Also confirm the Power is installed in the Powers panel.

**Pricing estimate shows $0 for a service**
Some services require fields beyond what the schema marks as required. The `pricing-estimate` skill always calls `get_service_fields` first to discover the correct configuration. If you build estimates manually, do the same and use `catalog.minimalConfig` as your starting point.

**draw.io icons appear broken or invisible**
There are two icon patterns in `mxgraph.aws4`: service-level icons require `strokeColor=#ffffff`, while resource-level icons require `strokeColor=none`. Mixing them up causes broken icons. The `aws-architecture-diagram` skill handles this automatically through the icon reference files.

## Credits

Parts of this Power were adapted from open-source projects:

- **`aws-architecture-diagram`**: based on [aws-architecture-diagram-skill](https://github.com/vidanov/aws-architecture-diagram-skill) by Alexey Vidanov (MIT).
- **Well-Architected skills** (`wa-review`, pillar skills, `architecture-decision-record`, `migration-readiness`): started from AWS's [sample-well-architected-skills-and-steering](https://github.com/aws-samples/sample-well-architected-skills-and-steering) (MIT-0) and were rewritten and extended here.
- **MCP servers**: [sample-aws-pricing-calculator-mcp](https://github.com/aws-samples/sample-aws-pricing-calculator-mcp) and [aws-pricing-mcp-server](https://github.com/awslabs/mcp/tree/main/src/aws-pricing-mcp-server), run as external dependencies.

Details and license texts are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License and author

Distributed under the [MIT](LICENSE) license.
Author: [João Gaioso](https://github.com/gaioso-blog) · Repository: <https://github.com/gaioso-blog/aws-architect-utils>
