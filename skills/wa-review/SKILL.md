---
name: "wa-review"
description: "Perform a full AWS Well-Architected Framework review of a workload, evaluating all six pillars and producing a prioritized findings report with actionable recommendations. Use when the user asks for a Well-Architected review, architecture assessment, WA review, pillar evaluation, or workload health check."
license: "MIT"
metadata:
  author: "João Gaioso"
  version: "1.1.0"
---

# Well-Architected Review

## Prerequisites Checklist

- [ ] Workload name and brief description available
- [ ] Architecture overview provided (services, data flows, integrations)
- [ ] Business criticality known (revenue-generating, internal tool, compliance-sensitive, etc.)
- [ ] Stakeholder context understood (team maturity, existing pain points)

## Step 1: Define the workload scope

Ask the user to describe the workload:

> What workload would you like me to review? Please share:
> - **Workload name** and brief description
> - **Architecture diagram or description** (services, data flows, integrations)
> - **Code or IaC to analyze** (CDK, CloudFormation, Terraform, SAM, CI/CD configs), if available
> - **Business criticality** (revenue-generating, internal tool, compliance-sensitive, etc.)
> - **Current pain points** (optional — anything you already know is problematic)

If the user has already provided architecture details, skip the prompt and proceed. Do not ask for code when the description is enough for a meaningful review.

## Step 2: Discover evidence and identify applicable lens

If code or IaC is available, analyze it before evaluating: resources and their configuration (IAM, encryption, network, multi-AZ, backups, scaling), deployment pipelines, and monitoring. Record the file path and line for anything you will cite. Note the primary IaC dialect (CDK, CloudFormation, Terraform, SAM).

---STOP---
**Checkpoint** (only when you analyzed code or IaC): present a short summary of what you found (resources, patterns, scope analyzed) and ask whether to proceed with the evaluation or adjust the scope. Do NOT continue until the user confirms. When the workload was only described verbally, skip this checkpoint.
---

Determine if a specialized WA Lens applies:
- SaaS, Serverless, Data Analytics, Machine Learning, IoT, SAP, Games, Financial Services, Healthcare, etc.

If a lens applies, note it and incorporate lens-specific questions in the review.

## Step 3: Evaluate each pillar

For each of the six pillars, assess the workload against key best practices:

### Operational Excellence
- How are changes deployed? (CI/CD, IaC, rollback strategy)
- How is the workload monitored? (metrics, alarms, dashboards)
- How are operational events handled? (runbooks, on-call, post-incident reviews)

### Security
- How are identities and permissions managed? (IAM, least privilege, federation)
- How is data protected? (encryption at rest/transit, key management)
- How are security events detected and responded to? (GuardDuty, Security Hub, incident response)

### Reliability
- How does the workload handle component failures? (multi-AZ, retries, circuit breakers)
- How is capacity managed? (auto-scaling, load testing, quotas)
- How are changes managed to avoid outages? (deployment strategies, health checks)

### Performance Efficiency
- Are the right resource types and sizes selected? (instance types, storage tiers)
- How is performance monitored? (latency percentiles, bottleneck identification)
- Are there opportunities for caching, CDN, or async processing?

### Cost Optimization
- Are resources right-sized? (utilization metrics, Savings Plans, Reserved Instances)
- Are there idle or orphaned resources?
- Is the pricing model appropriate? (on-demand vs spot vs reserved, serverless vs provisioned)

### Sustainability
- Is resource utilization maximized? (right-sizing, scaling to zero)
- Are managed services used where possible?
- Is data lifecycle managed? (tiering, expiration, compression)

### Evidence rule

Base every finding on explicit evidence: a file and line, a configuration value, or something the user stated. Absence of information is not evidence of absence. If the description or code does not cover a control, do not report it as missing. Mark it **Cannot Determine** and state what would resolve it (an artifact, metric, or interview answer).

## Step 4: Classify findings

For each finding, assign:
- **Severity**: 🔴 High Risk Issue (HRI) | 🟡 Medium Risk Issue (MRI) | 🟢 Improvement opportunity
- **Pillar**: Which pillar it belongs to
- **Evidence**: File and line, configuration, or the user's statement
- **Impact**: What could go wrong if not addressed
- **Effort**: Low / Medium / High to remediate

Leave severity blank for **Cannot Determine** items. Never turn uncertainty into a High Risk Issue.

Flag cross-pillar trade-offs where a recommendation in one pillar affects another (e.g., multi-AZ raises cost, stricter encryption affects performance).

## Step 5: Produce the report

Output a structured report:

```markdown
# Well-Architected Review: {Workload Name}

## Summary
- **Date**: {date}
- **Pillars reviewed**: 6/6
- **Lens applied**: {lens or "General"}
- **Findings**: {X} HRI, {Y} MRI, {Z} Improvements, {W} Cannot Determine
- **Strengths**: {2-3 things the workload already does well}

## High Risk Issues
{For each HRI: description, evidence, impact, recommendation, effort, AWS services to use, and a short **Fix:** snippet}

## Medium Risk Issues
{For each MRI: description, evidence, impact, recommendation, effort}

## Improvement Opportunities
{For each improvement: description, benefit, recommendation}

## Cannot Determine
{For each: the control, why it is unclear, and the artifact or answer needed to decide}

## Cross-Pillar Trade-offs
{Only if relevant}

## Prioritized Remediation Plan
{Ordered list of actions by impact and effort}

## Next Steps
{Concrete actions the team should take}
```

For each HRI, the **Fix:** snippet is minimal and ready to copy. Use the workload's IaC dialect from Step 2, or AWS CLI commands when there is no IaC. It appears in the report only. Do not apply it to the user's code.

## Step 6: Offer follow-up

After delivering the report, offer:

> Would you like me to:
> - Deep-dive into a specific pillar? (e.g., `security-assessment`, `reliability-improvement-plan`, `cost-optimization-audit`)
> - Create an implementation plan for a specific finding?
> - Generate IaC templates to remediate an issue?
> - Record a decision as an ADR with the `architecture-decision-record` skill?
> - Draw the architecture with the `aws-architecture-diagram` skill?

## Calibration Guidance

- A workload with multi-AZ, encryption, CI/CD with rollback, monitoring, and auto-scaling is mature. Most findings should be improvements, not High Risk.
- Do not manufacture High Risk findings for a well-built workload. Accuracy matters more than alarm.
- For low or standard criticality, accept simpler architectures (single-region is fine for an internal tool). For critical workloads, apply stricter standards (multi-region DR, tested failover, tight RTO/RPO).
- Every finding needs concrete evidence. No generic recommendations without backing.
- Acknowledge strengths. A mature workload should feel validated, not only criticized.
