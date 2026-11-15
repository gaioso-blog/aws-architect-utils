---
name: "sustainability-optimization"
description: "Assess a workload's environmental sustainability posture against the Well-Architected Sustainability pillar, identifying opportunities to reduce carbon footprint through resource efficiency, managed services, and architectural optimization. Use when the user wants to reduce environmental impact, optimize resource utilization for sustainability, evaluate Graviton adoption, or meet carbon footprint goals."
license: "MIT"
metadata:
  author: "João Gaioso"
  version: "1.1.0"
---

# Sustainability Optimization Assessment

## Prerequisites Checklist

- [ ] Architecture overview available (compute, storage, database, networking services)
- [ ] Utilization patterns known (average CPU/memory, traffic patterns, idle periods)
- [ ] Region selection rationale understood (proximity, compliance, or legacy)
- [ ] Sustainability goals defined (optional — organizational carbon targets, reporting requirements)

## Step 1: Gather context

Ask the user:

> What workload would you like me to assess for sustainability? Please share:
> - **Architecture overview** (compute, storage, database, networking services)
> - **Code or IaC to analyze** (instance types, lifecycle policies, log retention, Dockerfiles, CI/CD configs), if available
> - **Utilization patterns** (average CPU/memory utilization, traffic patterns, idle periods)
> - **Region selection rationale** (proximity to users, compliance, or legacy?)
> - **Sustainability goals** (optional — organizational carbon targets, reporting requirements)

If context is already provided, proceed directly. If code or IaC is available, analyze it and record the file and line for anything you will cite. Then present a short summary of what you found and wait for the user to confirm before assessing. Skip this checkpoint when the workload was only described verbally.

### Evidence rule

Base every finding on explicit evidence: a file and line, a configuration value, a metric, or something the user stated. Absence of information is not evidence of absence. Actual utilization usually needs CloudWatch or Compute Optimizer data. When the evidence is not available, mark it **Cannot Determine** and state what data would resolve it.

## Step 2: Assess resource utilization

Evaluate how effectively provisioned resources are used:

- **Compute utilization** — Average CPU and memory usage across instances/containers. Are instances idle during off-hours?
- **Storage efficiency** — Are old/unused objects retained? Are lifecycle policies in place? Is storage class appropriate for access frequency?
- **Database utilization** — Is provisioned capacity matched to actual demand? Are there idle read replicas?
- **Network efficiency** — Are data transfers minimized? Are endpoints co-located where possible?
- **Over-provisioning** — Are resources sized for peak when demand is variable?

## Step 3: Evaluate architecture efficiency

Assess:

- **Serverless adoption** — Could provisioned compute be replaced with Lambda, Fargate, or Aurora Serverless to scale to zero?
- **Managed services** — Are there self-managed workloads (Kafka, Elasticsearch, Redis) that could use managed equivalents with better utilization?
- **Graviton adoption** — Are ARM-based instances used where supported? (better performance per watt)
- **Instance generation** — Are older generations in use (m4, t2) where newer ones (m7g, t4g) are more efficient?
- **Async patterns** — Are synchronous or polling processes that could be event-driven identified? (reduces idle compute)
- **Batch optimization** — Are batch jobs scheduled during low-carbon grid periods? Are they right-sized?

## Step 4: Assess data management practices

Evaluate:

- **Data lifecycle** — Are retention policies defined and enforced? Is cold data moved to Glacier/Deep Archive? Do S3 buckets lack lifecycle rules?
- **Log and backup retention** — Are CloudWatch log groups set to never expire? Is backup retention beyond 90 days justified by compliance?
- **Expiration** — Is DynamoDB TTL used for temporal data? Are old snapshots cleaned up?
- **Deduplication and compression** — Is redundant data eliminated, and are stored and transferred payloads compressed?
- **Tiered storage** — Is Intelligent-Tiering used for unpredictable access patterns?
- **Data proximity** — Is data stored close to where it's processed?

## Step 5: Evaluate scaling and scheduling

Assess:

- **Scale-to-zero** — Can non-production environments shut down outside business hours? Do they run 24/7 at production scale?
- **Scheduled scaling** — Are predictable low-traffic periods handled with reduced capacity?
- **Right-sizing cadence** — How often are instance types and sizes reviewed?
- **Spot Instances** — Are fault-tolerant workloads using Spot for better resource pooling?
- **Region-aware scheduling** — Are flexible workloads routed to regions with lower carbon intensity? Do not recommend a region change without weighing latency and data residency.

## Step 6: Assess software and code efficiency

Evaluate:

- **Algorithmic efficiency** — Are there known inefficient algorithms or unnecessary computation?
- **Caching** — Does caching reduce redundant computation and data retrieval?
- **Payload optimization** — Are API responses, assets, and transfers minimized? Are there chatty APIs or individual calls where batch operations exist?
- **Framework efficiency** — Are lightweight runtimes used where possible? (compiled languages vs interpreted for compute-heavy tasks)
- **Client impact** — Is downstream device energy considered? (page weight, client-side computation)

## Step 7: Assess development and deployment efficiency

When container, CI/CD, or environment configuration is available, check:
- Large container images without multi-stage builds
- CI/CD pipelines without dependency or layer caching, or running full builds where incremental builds would work
- Test and preview environments without automatic teardown or TTL
- Artifact and image repositories without retention and cleanup rules

## Step 8: Produce findings

Output:

```markdown
# Sustainability Assessment: {Workload Name}

## Summary
- **Estimated utilization efficiency**: {percentage}
- **Key waste areas**: {top 2-3}
- **Findings**: {X} High Impact, {Y} Medium Impact, {Z} Improvements, {W} Cannot Determine
- **Strengths**: {2-3 things already efficient}

## High-Impact Findings
{Each: what's wasteful, evidence (file:line, metric, or user statement), estimated carbon/resource impact, how to fix, effort required}

## Optimization Opportunities

### Resource Utilization
| Resource | Current Utilization | Target | Action |
|----------|-------------------|--------|--------|
| {resource} | {current %} | {target %} | {action to take} |

### Architecture Efficiency
{Each: current approach, sustainable alternative, expected improvement}

### Data Management
{Each: current practice, optimized practice, storage/transfer reduction}

### Scheduling & Scaling
{Each: current behavior, optimized behavior, resource hours saved}

### Development & Deployment
{Each: current practice, optimized practice, expected benefit}

## Cannot Determine
{Each: the item, why it is unclear, and the data needed to decide (e.g., Compute Optimizer recommendations)}

## Sustainability Scorecard
| Domain | Score | Key Gap |
|--------|-------|---------|
| Resource Utilization | {1-5} | {gap} |
| Architecture Efficiency | {1-5} | {gap} |
| Data Management | {1-5} | {gap} |
| Scaling & Scheduling | {1-5} | {gap} |
| Software Efficiency | {1-5} | {gap} |

## Prioritized Remediation Plan
{Ordered by carbon impact and implementation effort. Note where a change also reduces cost.}

## AWS Sustainability Tools
- **Customer Carbon Footprint Tool** — Track emissions in the AWS console
- **Compute Optimizer** — Right-size recommendations
- **S3 Storage Lens** — Storage efficiency insights
- **Trusted Advisor** — Idle resource detection

## Next Steps
{Concrete actions: quick wins to implement now, architectural changes to plan}
```

## Step 9: Offer follow-up

After delivering the assessment, offer:

> Would you like me to:
> - Quantify the carbon impact of a specific optimization?
> - Design a scale-to-zero strategy for non-production environments?
> - Create a resource right-sizing implementation plan?
> - Evaluate Graviton migration feasibility for your workloads?
> - Estimate the cost impact with the `pricing-estimate` skill?

## Calibration Guidance

- Frame findings as resource efficiency gains, not blame.
- Many sustainability improvements also reduce cost. Say so when it applies.
- Never turn uncertainty into a High Impact finding. Actual utilization needs real data, so recommend Compute Optimizer or CloudWatch metrics under Cannot Determine.
- Do not manufacture findings for an already efficient workload.
- Acknowledge strengths. A workload that is already efficient should feel validated, not only criticized.
