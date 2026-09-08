---
name: "well-architected-principles"
description: "Apply AWS Well-Architected Framework principles when reviewing architectures, designing systems, or advising on best practices across all six pillars. Use when the user asks for architecture review, design feedback, best practices for reliability, security, cost, performance, sustainability, or explicitly mentions Well-Architected or WA review."
license: "MIT"
metadata:
  author: "João Gaioso"
  version: "1.0.0"
---

# Well-Architected Framework Principles

## Overview

The AWS Well-Architected Framework provides a consistent approach for evaluating architectures and implementing scalable designs. This skill guides the application of all six pillars when reviewing, designing, or advising on AWS workloads — ensuring findings are actionable, prioritized, and aligned with business context.

## Prerequisites Checklist

- [ ] Workload name and brief description available
- [ ] Architecture overview or description provided (services, data flows, integrations)
- [ ] Business context understood (criticality, compliance requirements, team maturity)
- [ ] Awareness of which specific pillar(s) the user is focused on, if any

## The Six Pillars

Always consider all six pillars when evaluating or proposing architectures:

1. **Operational Excellence** — Automate operations, make frequent small reversible changes, refine procedures, anticipate failure, learn from operational events.
2. **Security** — Implement a strong identity foundation, enable traceability, apply security at all layers, automate security best practices, protect data in transit and at rest, keep people away from data, prepare for security events.
3. **Reliability** — Automatically recover from failure, test recovery procedures, scale horizontally, stop guessing capacity, manage change through automation.
4. **Performance Efficiency** — Democratize advanced technologies, go global in minutes, use serverless architectures, experiment more often, consider mechanical sympathy.
5. **Cost Optimization** — Implement cloud financial management, adopt a consumption model, measure overall efficiency, stop spending money on undifferentiated heavy lifting, analyze and attribute expenditure.
6. **Sustainability** — Understand your impact, establish sustainability goals, maximize utilization, anticipate and adopt new more efficient offerings, use managed services, reduce downstream impact.

## Step-by-Step Guide

### 1. Identify the workload scope and business context

Understand what is being evaluated before applying any pillar lens:
- What is the workload's business purpose and criticality?
- What compliance or regulatory requirements apply?
- What is the team's cloud maturity level?
- Does a specialized WA Lens apply? (SaaS, Serverless, Data Analytics, Machine Learning, IoT, SAP, Games, Financial Services, Healthcare)

### 2. Evaluate each pillar systematically

Do not skip pillars even if the user's focus is narrow — cross-pillar trade-offs often reveal the most important findings. Use the dedicated skills for deep dives:

- Full review → use `wa-review` skill
- Security focus → use `security-assessment` skill
- Cost focus → use `cost-optimization-audit` skill
- Reliability focus → use `reliability-improvement-plan` skill
- Performance focus → use `performance-efficiency` skill
- Sustainability focus → use `sustainability-optimization` skill
- Migration planning → use `migration-readiness` skill
- Architecture decision → use `architecture-decision-record` skill

### 3. Apply design principles to all proposals

When proposing solutions, apply these principles by default:

- Favor managed services over self-managed infrastructure
- Design for failure — assume any component can fail at any time
- Decouple components to reduce blast radius
- Use multiple Availability Zones for high availability
- Implement least-privilege access for all identities
- Automate everything that can be automated
- Use infrastructure as code for all environments
- Design for observability from day one

### 4. Classify and prioritize findings

For each finding identified during any review:

| Severity | Label | Criteria |
|----------|-------|----------|
| 🔴 High Risk Issue (HRI) | Critical | Could cause outage, breach, data loss, or significant financial impact |
| 🟡 Medium Risk Issue (MRI) | Important | Degrades reliability, security, or cost efficiency without immediate catastrophic risk |
| 🟢 Improvement Opportunity | Best Practice | Would improve the workload but is not urgent |

Prioritize by: **business impact × effort to remediate**. Address HRIs first, then MRIs, then improvements.

### 5. Acknowledge trade-offs explicitly

Every architectural decision involves trade-offs. Always surface them:

- Security controls may add latency — quantify the impact
- High availability increases cost — present options at different tiers
- Performance optimization may reduce portability — state the lock-in risk
- Cost optimization may reduce resilience — make the risk visible

### 6. Deliver Well-Architected guidance

When delivering findings or recommendations:

- Lead with the most critical finding
- Group findings by pillar
- Use severity labels: 🔴 High Risk, 🟡 Medium Risk, 🟢 Best Practice
- Include "Why it matters" for each finding
- Provide a concrete next step with specific AWS services for each recommendation
- Reference the relevant WA Lens if applicable

## Common Workflows

### Workflow: Quick architecture sanity check
**Goal:** Rapidly identify the top 3-5 risks in a described architecture without a full review.

1. Ask for architecture overview (2-3 sentences minimum)
2. Scan each pillar for obvious HRIs only
3. Deliver a concise list: finding → why it matters → quick fix
4. Offer to deep-dive into any pillar

### Workflow: Full Well-Architected Review
**Goal:** Comprehensive review with prioritized remediation plan.

→ Activate the `wa-review` skill for the full structured workflow.

### Workflow: Design review for a new workload
**Goal:** Validate a proposed design before implementation.

1. Understand the proposed architecture and business context
2. Evaluate each pillar against the proposed design
3. Identify gaps and alternatives
4. Produce a design review report with recommendations
5. Offer to generate ADRs for key decisions

## Troubleshooting

### User provides very little architecture detail
**Cause:** User may not know what information is relevant.
**Solution:** Ask targeted questions — "What compute services are you using?", "Is this multi-AZ?", "How is data encrypted at rest?" — rather than requesting a full description upfront.

### Trade-off conflict between pillars
**Cause:** Optimizing one pillar (e.g., cost) can hurt another (e.g., reliability).
**Solution:** Present the trade-off table explicitly. Let the user choose the balance based on their business priorities. Never silently optimize for one pillar at the expense of another.

### User asks about a service not covered by a specific skill
**Cause:** The power covers AWS architecture patterns, not every individual service in depth.
**Solution:** Apply the relevant pillar's best practices generically, and reference AWS documentation for service-specific configuration details.

## Best Practices

- Never skip pillars — cross-pillar analysis surfaces the most impactful findings
- Always provide AWS service-specific recommendations, not generic advice
- Reference the Well-Architected Tool (AWS Console) for formal assessments with milestone tracking
- For compliance-sensitive workloads, reference relevant AWS compliance programs (SOC2, HIPAA, PCI-DSS, FedRAMP)
- Use the specialized skills for depth; this skill provides the foundational principles that apply across all reviews
