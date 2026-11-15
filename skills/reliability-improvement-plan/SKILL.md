---
name: "reliability-improvement-plan"
description: "Identify single points of failure, assess recovery capabilities, and produce a prioritized remediation plan aligned with the Well-Architected Reliability pillar. Use when the user wants to improve availability, eliminate SPOFs, define RTO/RPO targets, assess disaster recovery, or harden a workload against failures."
license: "MIT"
metadata:
  author: "João Gaioso"
  version: "1.1.0"
---

# Reliability Improvement Plan

## Prerequisites Checklist

- [ ] Architecture overview available (services, regions, AZs, dependencies)
- [ ] Availability target defined (99.9%, 99.95%, 99.99%, etc.)
- [ ] Recovery objectives known or desired (RTO and RPO)
- [ ] Past incidents or known failure modes available (optional but valuable)

## Step 1: Gather context

Ask the user:

> What workload would you like me to assess for reliability? Please share:
> - **Architecture overview** (services, regions, AZs, dependencies)
> - **Code or IaC to analyze** (ASG, RDS, queue, and deployment configs), if available
> - **Availability target** (99.9%, 99.95%, 99.99%, etc.)
> - **Recovery objectives** (RTO and RPO if defined)
> - **Past incidents** (optional — recent outages or near-misses)

If context is already provided, proceed directly. If code or IaC is available, analyze it and record the file and line for anything you will cite. Then present a short summary of what you found and wait for the user to confirm before assessing. Skip this checkpoint when the workload was only described verbally.

### Evidence rule

Base every finding on explicit evidence: a file and line, a configuration value, or something the user stated. Absence of information is not evidence of absence. If a control is not covered by the code or description (for example, whether DR drills actually run), mark it **Cannot Determine** and state what would resolve it.

## Step 2: Identify single points of failure

For each component, ask: "What happens if this fails?"

Check for:
- Single-AZ deployments (databases, compute, caches)
- Single-region dependencies with no failover
- Undeplicated data stores (no backups, no read replicas)
- Hard dependencies on third-party services without fallback
- Single NAT Gateway, single bastion, single load balancer
- Shared-nothing vs shared-everything bottlenecks

## Step 3: Assess recovery capabilities

Evaluate:
- **Backup strategy** — Are backups automated, tested, and cross-region? Is retention adequate (under 7 days for production data is a red flag)?
- **Failover mechanisms** — Is failover automatic or manual? How long does it take?
- **Health checks** — Are they deep enough to detect real failures?
- **Deployment rollback** — Can a bad deploy be reverted in minutes?
- **Dependency isolation** — Does one service failure cascade?
- **Chaos engineering** — Are failure scenarios tested proactively? (FIS experiments, DR runbooks)

## Step 4: Evaluate scaling and capacity

Assess:
- Is auto-scaling configured with appropriate min/max/cooldown? (min equal to max leaves no headroom)
- Are service quotas monitored and increased proactively?
- Is there load shedding or throttling for overload scenarios?
- Are queues used to absorb traffic spikes?
- Is capacity tested under peak load?

## Step 5: Assess change management

Evaluate:
- Are deployments canary or blue/green? (all-at-once to production is a red flag)
- Are database migrations backward-compatible?
- Is there automated rollback on health check failure?
- Are changes tested in a staging environment that mirrors production?

## Step 6: Assess resilience patterns in code

When application code or configuration is available, check:
- Timeouts on every external call (HTTP clients, database connections). A Lambda timeout must be shorter than its API Gateway timeout.
- Retries with backoff on SDK clients, and circuit breakers on unreliable dependencies
- Idempotency on event-driven processing (idempotency keys, deduplication)
- Dead-letter queues or on-failure destinations on async invocations (Lambda, SQS, EventBridge)
- Graceful degradation and fallback logic when a dependency fails

## Step 7: Produce the plan

Output:

```markdown
# Reliability Improvement Plan: {Workload Name}

## Current State
- **Availability target**: {target}
- **Estimated current availability**: {estimate}
- **RTO**: {current} → {target}
- **RPO**: {current} → {target}
- **Strengths**: {2-3 things already resilient}

## Single Points of Failure
| Component | Failure Impact | Current Mitigation | Gap | Evidence |
|-----------|---------------|-------------------|-----|----------|
| {component} | {impact} | {mitigation or "None"} | {what's missing} | {file:line or user statement} |

## Cannot Determine
{Each: the item, why it is unclear, and the artifact or answer needed to decide}

## Remediation Plan

### Phase 1: Critical (address immediately)
{Each: SPOF to eliminate, how, AWS services to use, expected availability gain, and a short **Fix:** snippet}

### Phase 2: Important (next 30 days)
{Each: improvement, implementation approach, benefit}

### Phase 3: Hardening (next 90 days)
{Each: advanced resilience measure, chaos testing, multi-region}

## Architecture Recommendations
{Specific changes: multi-AZ, read replicas, circuit breakers, async patterns, etc.}

## Testing Plan
{How to validate each improvement: failover drills, load tests, game days}
```

For Phase 1 items, the **Fix:** snippet is minimal and ready to copy. Use the workload's IaC dialect, or AWS CLI commands when there is no IaC. It appears in the report only. Do not apply it to the user's code.

## Calibration Guidance

- Match expectations to the availability target. 99.9% does not require multi-region. 99.99% usually does.
- For data pipelines, prioritize data durability over compute availability.
- Single-AZ production databases, stateful resources with no backups, and external calls without timeouts are high risk for any workload of standard or higher criticality.
- Never turn uncertainty into a critical finding. Items you cannot verify go under Cannot Determine.
- Do not manufacture critical findings for a workload that is already multi-AZ, backed up, and deployed with rollback.
- Acknowledge strengths. A resilient workload should feel validated, not only criticized.
