---
name: "cost-optimization-audit"
description: "Analyze an AWS architecture for cost waste, right-sizing opportunities, and pricing model improvements aligned with the Well-Architected Cost Optimization pillar. Use when the user wants to reduce AWS costs, audit spending, find savings, right-size resources, or evaluate Reserved Instances, Savings Plans, or Spot usage."
license: "MIT"
metadata:
  author: "João Gaioso"
  version: "1.2.0"
---

# Cost Optimization Audit

## Prerequisites Checklist

- [ ] Architecture overview available (services used, rough monthly spend if known)
- [ ] Traffic patterns understood (steady, spiky, seasonal, predictable growth)
- [ ] Current commitment status known (Savings Plans, Reserved Instances, existing contracts)
- [ ] Budget constraints or savings targets defined (optional but helpful)

## Step 1: Gather context

Ask the user:

> What workload or AWS environment would you like me to audit for cost optimization? Please share:
> - **Architecture overview** (services used, rough monthly spend if known)
> - **Code or IaC to analyze** (instance types, storage, lifecycle and retention settings), if available
> - **Traffic patterns** (steady, spiky, predictable growth, seasonal)
> - **Commitment status** (Savings Plans, Reserved Instances, existing contracts)
> - **Budget constraints or targets** (optional)

If context is already provided, proceed directly. If code or IaC is available, analyze it and record the file and line for anything you will cite. Then present a short summary of what you found and wait for the user to confirm before auditing. Skip this checkpoint when the workload was only described verbally.

### Evidence rule

Base every finding on explicit evidence: a file and line, a configuration value, a spend figure, or something the user stated. Absence of information is not evidence of absence. Actual utilization and spend usually need Cost Explorer, Compute Optimizer, or CloudWatch data. When the evidence is not available, mark it **Cannot Determine** and state what data would resolve it.

### Price lookups

Use the `aws-pricing-api` MCP server whenever a finding depends on a unit price (instance-type comparisons, gp2 vs gp3, Graviton vs x86, storage classes, Reserved Instance vs On-Demand). Do not quote prices from memory.

| Tool | When to use |
|------|-------------|
| `get_pricing_service_codes` | Find the service code when it is not obvious (e.g., `AmazonES` for OpenSearch, `AWSLambda` for Lambda) |
| `get_pricing_service_attributes` | Discover the filterable dimensions for a service (e.g., `instanceType`, `volumeApiName`, `storageClass`) |
| `get_pricing_attribute_values` | Get the exact valid values for those dimensions — never guess filter values |
| `get_pricing` | Get the unit prices, using only discovered values in `filters` |

- Use the workload's region. If it is unknown, ask before querying.
- Compare options in a single `get_pricing` call with an `ANY_OF` filter instead of one call per option.
- For large services (EC2, RDS), use 2–3 filters and `output_options` (`pricing_terms`, `product_attributes`, `exclude_free_products`) to keep responses small.
- Record each price with its source and date, e.g. "AWS Price List API, `us-east-1`, {date}".
- The API returns On-Demand and Reserved Instance prices only. **Spot and Savings Plans rates are not available** — mark those savings as estimates and point to the Savings Plans or Spot pricing pages.
- If the server is unavailable or returns an error (usually missing AWS credentials or `pricing:*` permissions), say so, mark the affected prices "to be confirmed", and continue the audit.

## Step 2: Identify waste

Look for:
- **Idle resources** — unattached EBS volumes, unused Elastic IPs, idle load balancers, stopped instances with attached storage
- **Over-provisioned resources** — instances with <20% CPU/memory utilization, over-sized RDS instances, over-provisioned DynamoDB capacity or EBS/RDS IOPS, oversized Lambda memory for simple operations
- **Orphaned resources** — old snapshots, unused AMIs, stale log groups, abandoned S3 buckets
- **Unbounded growth** — S3 buckets without lifecycle rules or with versioning and no expiry for old versions, CloudWatch log groups set to never expire, long backup retention without justification
- **Redundant data transfer** — cross-AZ traffic that could be avoided, NAT Gateway costs for S3/DynamoDB (use gateway VPC endpoints), static content served without CloudFront, cross-region replication without a business reason

## Step 3: Evaluate pricing models

Assess:
- Are Savings Plans or Reserved Instances used for steady-state workloads?
- Could Spot Instances cover fault-tolerant or batch workloads?
- Would serverless (Lambda, Fargate, Aurora Serverless) reduce cost for variable workloads?
- Are S3 storage classes optimized? (Intelligent-Tiering, Glacier for archives)
- Is DynamoDB in the right capacity mode (on-demand vs provisioned) for its traffic?
- Is there opportunity for Graviton-based instances? (better price-performance)
- Are cheaper equivalents available? (gp3 instead of gp2 EBS volumes, HTTP API instead of REST API Gateway where the features are not needed). Verify against current pricing with `get_pricing` before quoting savings.

## Step 4: Assess architecture efficiency

Evaluate:
- Could caching reduce compute/database load? (ElastiCache, CloudFront, DAX)
- Are there synchronous calls that could be async? (SQS, EventBridge — reduces over-provisioning)
- Is data lifecycle managed? (S3 lifecycle policies, RDS snapshot retention, log expiration)
- Are environments right-sized for their purpose? (dev/test smaller than prod, scheduled scaling or shutdown outside business hours)

## Step 5: Assess cost visibility and governance

Check:
- Are cost allocation tags applied consistently?
- Are AWS Budgets and Cost Anomaly Detection configured?
- Do temporary resources (test environments, experiments) have a TTL or lifecycle policy?

Missing visibility is an improvement opportunity, not a critical finding.

## Step 6: Quantify savings

For each recommendation, estimate:
- **Current cost** (monthly)
- **Projected cost** after change
- **Savings** ($ and %)
- **Effort** to implement (Low / Medium / High)
- **Risk** of the change

When absolute spend is unknown, give savings as a relative percentage and say so. Do not invent dollar figures.

When the configuration is known (instance type, volume size, storage class, region), compute current and projected cost from `get_pricing` unit prices times the stated quantity, and show the unit price and its source next to the figure.

## Step 7: Produce the report

Output:

```markdown
# Cost Optimization Audit: {Workload Name}

## Summary
- **Estimated current monthly spend**: ${X} (or "unknown")
- **Potential monthly savings**: ${Y} ({Z}%)
- **Recommendations**: {N} total, {W} Cannot Determine
- **Strengths**: {2-3 things already cost-efficient}

## Quick Wins (< 1 day effort)
{Each: what to do, evidence (file:line, spend figure, or user statement), savings estimate, how to implement}

## Medium-Term Optimizations (1-2 weeks)
{Each: what to change, evidence, savings estimate, trade-offs}

## Strategic Changes (requires architecture work)
{Each: what to redesign, evidence, savings estimate, effort, risk}

## Cannot Determine
{Each: the item, why it is unclear, and the data needed to decide (e.g., Compute Optimizer, Cost Explorer)}

## Savings Summary
| Category | Current | Optimized | Savings |
|----------|---------|-----------|---------|
| Compute | | | |
| Storage | | | |
| Data Transfer | | | |
| Database | | | |
| Other | | | |
| **Total** | | | |

## Next Steps
{Concrete actions to start saving}
```

## Step 8: Offer follow-up

After delivering the report, offer:

> Would you like me to:
> - Generate a **before/after AWS Pricing Calculator estimate** to quantify the savings with a shareable link?
> - Create an implementation plan for a specific optimization?
> - Evaluate Reserved Instance or Savings Plan coverage for your compute fleet?
> - Deep-dive into a specific cost category (data transfer, storage, database)?

If the user wants a pricing estimate, activate the `pricing-estimate` skill to build a current-state and optimized-state estimate side by side using the `aws-pricing-calculator` MCP server.

## Calibration Guidance

- Always assess trade-offs. Cost optimization must not introduce reliability risk without saying so.
- Never turn uncertainty into a savings claim. Items that need real utilization data go under Cannot Determine, with Compute Optimizer or Cost Explorer as the way to resolve them.
- Cite a list price only with its source and date, or mark it as "to be confirmed". Do not quote prices from memory as facts. The `aws-pricing-api` MCP server is the default source for list prices.
- Do not manufacture findings for an already efficient workload.
- Match the effort to the spend. A small workload does not justify a multi-week redesign for a few dollars.
- Acknowledge strengths. A cost-efficient workload should feel validated, not only criticized.
