# AWS Architect Utils

AWS architecture expert power for Kiro. Brings pricing estimates, Well-Architected reviews, ADRs, diagrams, security assessments, cost optimization, and migration planning into your Kiro sessions — activated automatically when you talk about AWS.

## What's included

**MCP Servers (tools)**
| Server | What it provides |
|---|---|
| `aws-pricing-calculator` | Build and export shareable AWS Pricing Calculator estimates via `calculator.aws` |
| `aws-pricing-api` | Real-time pricing data from the AWS Price List API |

**Skills**
| Skill | What it does |
|---|---|
| `wa-review` | Full Well-Architected review across all 6 pillars with prioritized findings |
| `cost-optimization-audit` | Identify waste, right-sizing opportunities, and pricing model improvements |
| `pricing-estimate` | Build a multi-service AWS cost estimate and generate a shareable `calculator.aws` link |
| `architecture-decision-record` | Generate WA-aligned ADRs with options evaluated and trade-off analysis |
| `security-assessment` | Deep-dive security posture assessment against the WA Security pillar |
| `reliability-improvement-plan` | Identify SPOFs and produce a phased remediation plan |
| `performance-efficiency` | Evaluate compute, caching, scaling, and data efficiency |
| `migration-readiness` | Assess workload readiness for AWS migration using the 7 Rs framework |
| `sustainability-optimization` | Reduce carbon footprint through resource efficiency and architectural optimization |
| `aws-architecture-diagram` | Generate draw.io diagrams with official AWS icons and a companion markdown guide |
| `well-architected-principles` | Core WA Framework principles applied across all architecture reviews and designs |

## Prerequisites

- **Node.js + npx** — for the AWS Pricing Calculator MCP
- **Python + uv/uvx** — for the AWS Pricing API MCP
  - Install: `curl -LsSf https://astral.sh/uv/install.sh | sh`
- **AWS credentials** configured (`~/.aws/credentials` or environment variables)
  - Minimum permissions: `pricing:*` (covers `GetProducts`, `DescribeServices`, `ListPriceLists`, `GetPriceListFileUrl`)

## Installation

### Kiro IDE (recommended)

1. Open Kiro IDE
2. Open the Powers panel
3. Click **Add Custom Power**
4. Select **Import power from GitHub**
5. Enter: `https://github.com/gaioso-blog/aws-architect-utils`
6. Click **Install**

### Manual (local directory)

```bash
git clone https://github.com/gaioso-blog/aws-architect-utils ~/Documents/powers/aws-architect-utils
```

Then in Kiro IDE: Powers panel → Add Custom Power → Local Directory → select the cloned folder.

## How it activates

Skills activate automatically based on the intent of your message — each skill's description includes a "Use when..." trigger that the agent matches against your request. You don't need to do anything special.

- Mention "estimate the cost of a serverless API" → `pricing-estimate` skill activates
- Mention "do a Well-Architected review" → `wa-review` skill activates
- Mention "create a draw.io diagram" → `aws-architecture-diagram` skill activates
- Mention "assess my AWS security posture" → `security-assessment` skill activates

The keywords in `plugin.json` (`aws`, `well-architected`, `pricing-estimate`, `aws-architecture-diagram`, `cost-optimization`, `cloud-migration`, `security-assessment`) are used for **discovery and search** in the Powers directory — not for chat activation.

## Usage examples

```
# Estimate pricing and get a shareable link
"How much would a serverless API with 10M requests/month cost on AWS? Give me a calculator link."

# Well-Architected review
"Do a Well-Architected review of my architecture: Lambda + API Gateway + DynamoDB, single-AZ"

# Cost audit
"Audit my AWS costs and find savings opportunities"

# Pricing estimate after a cost audit
"Now generate a before/after estimate with a shareable link showing the savings"

# Document an architecture decision
"Create an ADR comparing Aurora Serverless v2 vs RDS Multi-AZ PostgreSQL"

# Generate a diagram
"Create a draw.io diagram for a serverless e-commerce backend"

# Security assessment
"Assess the security posture of my AWS environment"

# Migration planning
"Assess readiness to migrate our on-prem Java monolith to AWS"
```

## Structure

```
aws-architect-utils/
├── plugin.json                              # Power manifest, keywords, author, license
├── mcp.json                                 # MCP server configuration
├── LICENSE                                  # MIT License
├── README.md                                # This file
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
Node.js is not installed or not in PATH. Install from [nodejs.org](https://nodejs.org) and make sure `npx` is accessible from your terminal.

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
If it fails, configure credentials via `aws configure` or set `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` environment variables. Minimum required permissions: `pricing:GetProducts` and `pricing:DescribeServices`.

**Pricing estimate shows $0 for a service**
Some services require fields beyond what's marked as required in the schema. The `pricing-estimate` skill always calls `get_service_fields` first to discover the correct configuration — if you're building estimates manually, do the same and use `catalog.minimalConfig` as your starting point.

**draw.io icons appear broken or invisible**
There are two icon patterns in `mxgraph.aws4` — service-level icons require `strokeColor=#ffffff` while resource-level icons require `strokeColor=none`. Mixing these up causes broken icons. The `aws-architecture-diagram` skill handles this automatically via the icon reference files.
