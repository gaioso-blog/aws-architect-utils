---
name: "performance-efficiency"
description: "Evaluate a workload's performance efficiency against the Well-Architected Performance Efficiency pillar, covering resource selection, scaling, monitoring, and optimization opportunities. Use when the user reports latency issues, wants to optimize throughput, evaluate caching strategies, improve scaling, or assess resource selection for their workload."
license: "MIT"
metadata:
  author: "João Gaioso"
  version: "1.1.0"
---

# Performance Efficiency Assessment

## Prerequisites Checklist

- [ ] Architecture overview available (compute, storage, database, networking services)
- [ ] Performance requirements defined (latency targets, throughput, concurrent users)
- [ ] Current performance baselines known (p50/p95/p99 latency, request rates, error rates)
- [ ] Known bottlenecks or suspected problem areas identified (optional)

## Step 1: Gather context

Ask the user:

> What workload would you like me to assess for performance efficiency? Please share:
> - **Architecture overview** (compute, storage, database, networking services)
> - **Code or IaC to analyze** (Lambda/ECS/ASG configs, queries, API handlers), if available
> - **Performance requirements** (latency targets, throughput needs, concurrent users)
> - **Current baselines** (p50/p95/p99 latency, request rates, error rates)
> - **Known bottlenecks** (optional — areas you suspect are underperforming)

If context is already provided, proceed directly. If code or IaC is available, analyze it and record the file and line for anything you will cite. Then present a short summary of what you found and wait for the user to confirm before assessing. Skip this checkpoint when the workload was only described verbally.

### Evidence rule

Base every finding on explicit evidence: a file and line, a configuration value, a metric, or something the user stated. Absence of information is not evidence of absence. Whether a resource is actually CPU-bound, or a cache hit ratio is low, usually needs CloudWatch data. When the evidence is not available, mark it **Cannot Determine** and state what metric would resolve it.

## Step 2: Evaluate resource selection

Assess whether optimal resource types are used:

- **Compute** — Are instance types matched to workload characteristics? (compute-optimized vs memory-optimized vs general purpose, Graviton adoption, Lambda memory and timeout, Fargate task sizing)
- **Storage** — Are storage tiers matched to access patterns? (gp3 vs io2, S3 classes, EFS vs FSx). gp2 volumes are a flag, since gp3 has a better baseline.
- **Database** — Is the database engine appropriate for the access pattern? (relational vs key-value vs document vs graph vs time-series)
- **Networking** — Are placement groups, enhanced networking, or accelerated transfers used where latency matters?
- **Accelerators** — Are GPUs, Inferentia, or custom hardware used where applicable?

## Step 3: Assess scaling and elasticity

Evaluate:

- Is auto-scaling configured with metrics that reflect actual demand? (not just CPU — consider queue depth, request count, custom metrics)
- Are scaling policies responsive enough? (target tracking vs step scaling, cooldown periods)
- Is there pre-warming, scheduled scaling, or provisioned concurrency for predictable or latency-sensitive traffic?
- Are there scaling bottlenecks? (database connections, DNS propagation, cold starts, max capacity set below expected peak)
- Is the architecture designed to scale horizontally? (stateless compute, distributed caching)

## Step 4: Evaluate caching strategy

Assess:

- Is data cached at the right layers? (CDN, API Gateway cache, application cache, database cache)
- Are cache hit ratios monitored? What are they?
- Is cache invalidation well-managed? (TTL-based, event-driven, or manual)
- Are hot spots identified and mitigated? (DAX for DynamoDB, ElastiCache for session/query data)
- Is content delivery optimized? (CloudFront with appropriate cache behaviors, edge functions)

## Step 5: Assess data and network optimization

Evaluate:

- Is data transfer minimized? (compression, pagination, field selection, binary protocols)
- Are synchronous calls that could be async identified? (SQS, EventBridge, Step Functions)
- Is connection management optimized? (connection pooling, RDS Proxy for serverless to RDS, keep-alive, HTTP/2)
- Are queries optimized? (indexes, query plans, read replicas for read-heavy workloads)
- Is data locality considered? (region selection, VPC endpoints, multi-region for global users)

## Step 6: Evaluate monitoring and optimization practices

Assess:

- Are performance metrics tracked at meaningful percentiles? (p50, p95, p99, not just averages)
- Are there performance budgets and alerts?
- Is load testing conducted regularly? (peak load, sustained load, spike scenarios)
- Is there a process for reviewing and acting on performance data?
- Are experiments conducted to evaluate new approaches? (A/B testing infrastructure changes)

## Step 7: Check application performance patterns

When application code is available, check:
- N+1 query patterns and missing indexes
- Sequential calls to independent services that could run in parallel
- Synchronous processing that could be asynchronous
- Lambda initialization (clients, connections) done inside the handler instead of outside it
- Lambda timeout equal to or longer than the caller's timeout
- Lambda left at the default 128 MB memory when it is CPU-bound
- API responses without compression, and cacheable GET endpoints without caching
- DynamoDB key design that creates hot partitions

## Step 8: Produce findings

Output:

```markdown
# Performance Efficiency Assessment: {Workload Name}

## Summary
- **Latency target**: {target} | **Current**: {p50/p95/p99}
- **Throughput target**: {target} | **Current**: {actual}
- **Findings**: {X} Critical, {Y} High, {Z} Medium, {W} Cannot Determine
- **Strengths**: {2-3 things already performing well}

## Critical Performance Issues
{Each: what's bottlenecked, evidence (file:line, metric, or user statement), impact on user experience, how to fix it, expected improvement}

## Optimization Opportunities

### Resource Selection
| Resource | Current | Recommended | Expected Improvement |
|----------|---------|-------------|---------------------|
| {resource} | {current config} | {recommended} | {improvement} |

### Scaling Improvements
{Each: current limitation, recommended change, implementation approach}

### Caching Opportunities
{Each: cache layer to add/improve, expected hit ratio, latency reduction}

### Data and Network Optimizations
{Each: current pattern, optimized pattern, expected benefit}

## Cannot Determine
{Each: the item, why it is unclear, and the metric or artifact needed to decide}

## Performance Scorecard
| Domain | Score | Key Gap |
|--------|-------|---------|
| Resource Selection | {1-5} | {gap} |
| Scaling & Elasticity | {1-5} | {gap} |
| Caching | {1-5} | {gap} |
| Data & Network | {1-5} | {gap} |
| Monitoring & Optimization | {1-5} | {gap} |

## Prioritized Remediation Plan
{Ordered by impact and effort: quick wins first, then architectural changes}

## Next Steps
{Concrete actions: load test scenarios to run, metrics to instrument, experiments to try}
```

## Step 9: Offer follow-up

After delivering the assessment, offer:

> Would you like me to:
> - Deep-dive into a specific bottleneck?
> - Design a caching strategy for a particular data flow?
> - Create a load testing plan?
> - Evaluate alternative architectures for a specific component?
> - Estimate the cost impact of a change with the `pricing-estimate` skill?

## Calibration Guidance

- Always assess trade-offs. Performance optimizations may increase cost or complexity.
- Match the effort to the stated requirements. A workload that meets its latency and throughput targets does not need optimization for its own sake.
- Never turn uncertainty into a Critical finding. Items that need runtime metrics go under Cannot Determine.
- Do not manufacture findings for a well-tuned workload. Accuracy matters more than alarm.
- Acknowledge strengths. A workload that is performing well should feel validated, not only criticized.
