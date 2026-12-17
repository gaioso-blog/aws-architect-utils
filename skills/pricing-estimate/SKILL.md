---
name: "pricing-estimate"
description: "Build an AWS Pricing Calculator estimate for one or more AWS services and return a shareable calculator.aws link. Use when the user wants to estimate AWS costs, get a price quote, calculate monthly spend, compare service configurations, or generate a shareable pricing estimate link."
license: "MIT"
metadata:
  author: "João Gaioso"
  version: "1.1.0"
---

# AWS Pricing Estimate

## Overview

Builds a fully configured AWS Pricing Calculator estimate using the `aws-pricing-calculator` MCP server and returns a shareable `calculator.aws` link. Supports any combination of AWS services, multi-region estimates, grouped line items, and cost-optimized pricing model suggestions (Reserved Instances, Savings Plans, Spot).

## Prerequisites Checklist

- [ ] AWS services to estimate identified (e.g., EC2, Lambda, RDS, S3)
- [ ] AWS region confirmed with the user — **never assume a default region**
- [ ] Usage profile known for each service (requests/month, storage GB, instance type, etc.)
- [ ] Pricing model preference confirmed for compute services (On-Demand, Reserved, Savings Plan, Spot)

## MCP Tools Reference

This skill uses the `aws-pricing-calculator` MCP server. Available tools:

| Tool | When to use |
|------|-------------|
| `search_services` | Find the correct service key when unsure (e.g. "Lambda", "S3") |
| `get_service_fields` | Discover required fields and valid options before adding a service — **always call this first** |
| `create_estimate` | Create a new empty estimate |
| `add_service` | Add one or more services to an existing estimate |
| `build_estimate` | One-shot: create + add + export in a single call (for small estimates) |
| `validate_estimate` | Dry-run preflight check before exporting |
| `export_estimate` | Save to calculator.aws and return the shareable URL |
| `import_estimate` | Load an existing estimate by URL or ID for modification |
| `get_estimate_cost` | Read the AWS-computed cost of a saved estimate (upfront, monthly, 12-month totals and per-line costs) — **only when the user explicitly asks for the computed cost**; requires Playwright + Chromium |
| `get_server_info` | Return the server version and capabilities — use when troubleshooting or to check which tools are enabled |

## Step-by-Step Guide

### 1. Confirm region and services

Before doing anything else:

- Ask the user which **AWS region** to use if not already specified. Never assume `us-east-1` or any default.
- Confirm the list of services to include.
- For compute services (EC2, Lambda, Fargate, RDS, ECS, EKS), confirm the **pricing model**:
  - Steady-state workloads → suggest Reserved Instances or Savings Plans
  - Variable/short-lived → On-Demand
  - Fault-tolerant batch → Spot

Example prompt to user:
> Which AWS region should I use for this estimate? And for your compute services, are these steady-state workloads (I'd recommend Reserved Instances or Savings Plans) or variable/short-lived (On-Demand)?

### 2. Discover service fields (CRITICAL — never skip)

For every service in the estimate, call `get_service_fields` before adding it. Some services require fields beyond what's marked as required — skipping this step results in $0 line items.

```
Tool: get_service_fields
Input: { "service": "<serviceKey>" }
```

- Use the `catalog.minimalConfig` from the response as the starting point for each service config
- Check `traps[]` for service-specific gotchas
- If the response has `status: "redirect_to_parent"`, re-call with one of the `child_service_codes`

### 3. Build the estimate

**Option A — Small estimates (≤ 5 services): use `build_estimate`**

Single call that creates, adds services, validates, and exports:

```
Tool: build_estimate
Input: {
  "name": "My Estimate",
  "services": [
    {
      "service": "<serviceKey>",
      "group": "<optional group name>",
      "config": {
        "region": "<region>",
        "description": "<line item label>",
        ... field values from get_service_fields ...
      }
    }
  ]
}
```

**Option B — Larger estimates (6+ services): use create + add + export**

```
Tool: create_estimate
Input: { "name": "My Estimate" }
→ returns estimate_id

Tool: add_service
Input: { "estimate_id": "<id>", "services": [ ... ] }
→ repeat in batches as needed

Tool: export_estimate
Input: { "estimate_id": "<id>" }
→ returns shareable_url
```

### 4. Validate before exporting (optional but recommended)

For estimates with many services or complex configs, run a preflight check:

```
Tool: validate_estimate
Input: { "estimate_id": "<id>" }
```

If `lint_verdict` is not clean, fix the flagged issues before exporting.

### 5. Export and present the result

```
Tool: export_estimate
Input: { "estimate_id": "<id>" }
→ returns { shareable_url, aws_estimate_id, services }
```

Present the result to the user:

```markdown
## AWS Pricing Estimate

| | |
|---|---|
| **Estimate name** | {name} |
| **Region** | {region} |
| **Services** | {N} line items |
| **Shareable link** | [Open in AWS Calculator]({shareable_url}) |

> The link above opens a fully editable estimate in AWS Pricing Calculator — share it or clone it to adjust configurations. Press **Update estimate** in the calculator to see the totals at current pricing.
```

The MCP server does not compute costs locally — `export_estimate` and `build_estimate` return the link, not the dollar amounts. **Never fill in cost figures from memory.** After presenting the link, offer to read the computed costs:

> Want me to read the AWS-computed monthly and 12-month totals for this estimate? It needs Playwright and Chromium installed locally (~150 MB).

### 6. (On request) Read the computed costs

Call this only when the user explicitly asks for the cost figures. Do not call it automatically after `export_estimate` or `build_estimate`.

```
Tool: get_estimate_cost
Input: { "estimate_id": "<shareable_url or bare estimate id>" }
→ returns { upfront_cost, monthly_cost, total_12_months_cost, pricing_as_of, rows, priced_estimate_url }
```

- The tool re-shares the estimate through the calculator UI, so it saves a **fresh copy under a new id** (`priced_estimate_url`). The original estimate is unchanged. Give the user the new link along with the figures.
- For ESC estimates, pass the full `pricing.calculator.aws.eu` URL. A bare id is read from the standard calculator.aws.
- If it returns `cost_available: false`, Playwright or Chromium is missing. Show the user the install commands from the response (`npm install playwright`, `npx playwright install chromium`, `npx playwright install-deps chromium`) and ask before running anything.

Then add the cost summary, citing `pricing_as_of`:

```markdown
### Cost Summary (AWS-computed, pricing as of {pricing_as_of})
| Service | Monthly | Upfront |
|---------|---------|---------|
| {service} | ${monthly} | ${upfront} |
| **Total** | **${monthly_cost}** | **${upfront_cost}** |

**12-month total:** ${total_12_months_cost} · [Priced estimate]({priced_estimate_url})
```

## Common Workflows

### Workflow: Quick single-service estimate
**Goal:** Fast estimate for one service (e.g., "how much does Lambda cost for 10M requests/month?")

1. Confirm region
2. Call `get_service_fields` for the service
3. Call `build_estimate` with the service config
4. Present the shareable URL and offer the computed cost (Step 6)

### Workflow: Full architecture estimate
**Goal:** Estimate the total cost of a multi-service architecture

1. Confirm region and list all services
2. Call `get_service_fields` for each service (can batch comma-separated keys)
3. Call `create_estimate` to get an `estimate_id`
4. Call `add_service` in batches (add all services)
5. Call `validate_estimate` to preflight
6. Call `export_estimate` and present the URL

### Workflow: Pricing model comparison
**Goal:** Compare On-Demand vs Reserved vs Savings Plan costs for compute

1. Build two estimates side by side — one On-Demand, one Reserved/SP
2. Export both and present both links
3. With the user's agreement, call `get_estimate_cost` on each to get the figures for the comparison table
4. Highlight the break-even point and recommendation

### Workflow: Modify an existing estimate
**Goal:** User provides an existing calculator.aws URL and wants to update it

1. Call `import_estimate` with the URL to load the existing config
2. Make the requested changes
3. Call `add_service` on the same `estimate_id` (or `create_estimate` for a fresh copy)
4. Export and return the new URL

### Workflow: Cost optimization follow-up
**Goal:** After a `cost-optimization-audit`, quantify savings with a before/after estimate

1. Build "Current state" estimate with existing configs
2. Build "Optimized state" estimate with recommended changes
3. Export both, then — with the user's agreement — call `get_estimate_cost` on each and present a savings comparison:

```markdown
| | Current | Optimized | Savings |
|---|---|---|---|
| Compute | ${X} | ${Y} | ${Z} ({%}) |
| Database | ${X} | ${Y} | ${Z} ({%}) |
| **Total** | **${X}** | **${Y}** | **${Z} ({%})** |

[Current estimate]({url1}) | [Optimized estimate]({url2})
```

## Critical Rules

- **Always call `get_service_fields` before `add_service`** — never guess field names from memory, they change between service versions
- **Always confirm region** — do not default to any region without explicit user confirmation
- **Never retry `add_service` on the same `estimate_id`** after a success — it appends and creates duplicates. If something went wrong, call `create_estimate` to start fresh
- **Descriptions must not contain `<`, `>`, or `&`** — these characters are rejected by the calculator API
- **Group names must not contain `<`, `>`, or `&`** — same restriction
- **For EC2 Dedicated Hosts** — use service code `ec2Enhancement` with `tenancy: "host"`, not `amazonEc2DedicatedHosts`
- **For ESC (European Sovereign Cloud)** — use region `eusc-de-east-1` and partition `aws-eusc`. Never mix ESC and standard regions in the same estimate
- **Never quote dollar amounts that did not come from `get_estimate_cost`** — without it, point the user to the shareable link instead

## Troubleshooting

### Estimate shows $0 for a service
**Cause:** Required pricing fields were not provided. Some fields are not marked required in the schema but are needed for the pricing engine to calculate a cost.
**Solution:** Call `get_service_fields` again and use the `catalog.minimalConfig` as the starting point. Pay special attention to `traps[]` entries.

### `add_service` returns a duplicate warning
**Cause:** A service with the same `(service, description)` pair already exists in the estimate.
**Solution:** Do not call `add_service` again. Call `create_estimate` to start a fresh estimate, then re-add all services with the corrected config.

### Service key not found
**Cause:** The service name passed to `get_service_fields` or `add_service` is incorrect.
**Solution:** Call `search_services` with the service display name (e.g., "AWS Lambda", "Amazon S3") to find the correct service key.

### `export_estimate` fails pre-save check
**Cause:** One or more service configs would produce a broken (non-editable/frozen) estimate.
**Solution:** The error response includes per-service details. Fix the flagged configs and retry. Use `validate_estimate` first to catch issues before the save attempt.

### `get_estimate_cost` returns `cost_available: false`
**Cause:** Playwright or the Chromium browser is not installed (they are an optional dependency of the MCP server).
**Solution:** Show the user the install commands returned in the response and ask before running them. Every other tool works without Playwright.

### A tool is missing from the server
**Cause:** The tool was disabled with `MCP_DISABLED_TOOLS` or the server version is older than expected.
**Solution:** Call `get_server_info` to check the version and enabled tools.

### Region not accepted
**Cause:** The region string doesn't match the expected format for the selected partition.
**Solution:** Use standard AWS region codes (e.g., `us-east-1`, `eu-west-1`, `ap-southeast-2`). For ESC use `eusc-de-east-1` with partition `aws-eusc`.

## Best Practices

- Use `group` to organize line items by environment (Production, Staging) or layer (Compute, Database, Networking) — groups support nested hierarchy with `/` separator (e.g., `"Production/Backend"`)
- Use descriptive `description` values per line item so the shared estimate is self-explanatory
- For cost-optimized estimates, always surface the pricing model recommendation to the user and get confirmation before building — don't silently choose On-Demand for steady-state workloads
- When estimates have 20+ line items, prefer `create_estimate` + multiple `add_service` calls + `export_estimate` over `build_estimate` to avoid token limits
- After exporting, remind the user the link is fully editable in AWS Pricing Calculator — they can clone it, adjust quantities, and share it with their team
