---
name: "migration-readiness"
description: "Assess a workload's readiness to migrate to AWS using Well-Architected principles, covering the 7 Rs, dependencies, risks, and a migration plan. Use when the user is planning a cloud migration, lift-and-shift, replatform, or refactor of an on-premises or other-cloud workload to AWS."
license: "MIT"
metadata:
  author: "João Gaioso"
  version: "1.1.0"
---

# Migration Readiness Assessment

## Prerequisites Checklist

- [ ] Current environment described (on-premises, other cloud, colocation)
- [ ] Application stack known (languages, frameworks, databases, middleware)
- [ ] Business drivers for migration identified (cost, agility, compliance, end-of-life hardware)
- [ ] Key dependencies catalogued (other systems, shared databases, network requirements)

## Step 1: Gather context

Ask the user:

> What workload are you planning to migrate? Please share:
> - **Workload name** and, if available, code directories or IaC to analyze
> - **Current environment** (on-premises, other cloud, colocation)
> - **Application stack** (languages, frameworks, databases, middleware)
> - **Dependencies** (other systems it talks to, shared databases, network requirements)
> - **Business drivers** (cost, agility, compliance, end-of-life hardware, etc.)
> - **Timeline constraints** (optional)

If context is already provided, proceed directly. If code or IaC is available, analyze it instead of asking for what it already shows.

## Step 2: Discover stack, infrastructure, and dependencies

Cover these three areas, using code and configuration when available and the user's description otherwise:

- **Application stack**: languages and runtimes (versions), frameworks, databases, message brokers, external APIs, configuration and secrets handling, OS-level dependencies, build and packaging.
- **Infrastructure**: server sizing, network topology (firewalls, load balancers, DNS), storage (SAN, NAS, file shares), database engine/version/size, monitoring, backup and DR, existing IaC (Terraform, Ansible, etc.).
- **Dependencies**: service-to-service communication (protocols, ports), shared databases, external and partner APIs, VPN tunnels, batch job ordering, authentication (LDAP, AD, SSO).

For each component record the technology and version, its AWS equivalent, migration complexity (simple lift / needs changes / needs rewrite), and the evidence (`file:line` or the user's statement).

Flag as **BLOCKER**:
- OS-specific or hardware-specific dependencies without a cloud equivalent (FPGA, USB dongles)
- Proprietary software with licensing restrictions (Oracle, specific Windows features)
- Hardcoded IPs or hostnames, local filesystem or shared-drive dependencies

Flag as **HIGH RISK**:
- Shared databases used by several services (they impose a migration ordering constraint)
- Tightly coupled components that must move together
- Latency-sensitive integrations that will span hybrid during migration
- Hard dependencies on on-premises systems that cannot move (require hybrid connectivity)

Group components into **migration waves** (what must move together).

---STOP---
**Checkpoint**: Discovery complete. Present before continuing:

> Mapped {X} components. Found {Y} blockers and {Z} high-risk dependencies, grouped into {N} migration waves.
>
> **Shall I proceed with the migration strategy and readiness assessment?**

Do NOT proceed past this point until the user confirms.
---

## Step 3: Determine migration strategy (7 Rs)

Evaluate each component (or wave), not only the workload as a whole:

| Strategy | When to use | Typical indicators |
|----------|-------------|--------------------|
| **Rehost** (lift & shift) | Fast migration, minimal changes, optimize later | Standard OS, containerizable, no OS-specific deps |
| **Replatform** (lift & reshape) | Small optimizations during move | Self-managed DB or cache that maps to RDS or ElastiCache |
| **Refactor** (re-architect) | Need cloud-native benefits, willing to invest | Monolith to decompose, stateful to stateless |
| **Repurchase** | Replace with SaaS (e.g., CRM → Salesforce) | Commercial software with a SaaS equivalent |
| **Retire** | No longer needed | Unused code or deprecated services |
| **Retain** | Not ready to move yet | Hard dependencies, compliance blockers |
| **Relocate** | VMware workloads → VMware Cloud on AWS | VMware-specific configuration |

Recommend a strategy with a justification based on the evidence from Step 2 and the user's drivers, not on assumptions.

## Step 4: Assess readiness by pillar

For each pillar give a status (Ready / Conditionally Ready / Not Ready), the evidence, and the key gap.

### Operational Excellence
- Is there IaC for the current environment? Can it be adapted?
- Are CI/CD pipelines in place and able to target AWS?
- Is monitoring portable or cloud-specific?

### Security
- Are there compliance requirements that affect region/service choice?
- How are secrets and certificates managed today?
- Are there network security dependencies (firewalls, IDS) that need equivalents?
- Is identity management compatible with IAM / IAM Identity Center?

### Reliability
- What is the current availability? What's the target post-migration?
- Are there HA/DR mechanisms that need to be replicated, and are backups tested?
- What's the acceptable downtime during migration?

### Performance Efficiency
- Are there latency-sensitive integrations or SLAs to keep during cutover?
- Are there hardware-specific dependencies (GPUs, FPGAs, specific CPU)?
- What are the current performance baselines?

### Cost Optimization
- What's the current TCO (hardware, licensing, operations, facilities)?
- What's the expected AWS cost? (rough estimate)
- Are there licensing implications (BYOL, license-included) or prepaid contracts?

### Sustainability
- Can the migration reduce the resource footprint?
- Are there opportunities to use Graviton, serverless, or managed services?

## Step 5: Identify and rate risks

Also consider: data volumes needing transfer planning (Snowball, DataSync, DMS), data residency or sovereignty, team skills gaps, and compliance re-certification.

Rate each risk by **Impact** (Minor: schedule slip / Moderate: significant rework or extended hybrid period / Severe: failed migration, data loss, long outage) and **Likelihood** (Low / Medium / High):

- **Critical**: Severe + High
- **High**: Severe + Medium or Low; Moderate + High
- **Medium**: Moderate + Medium or Low; Minor + High
- **Low**: Minor + Medium or Low

## Step 6: Produce the assessment

Output:

```markdown
# Migration Readiness Assessment: {Workload Name}

## Summary
- **Recommended strategy**: {strategy}
- **Readiness score**: {Ready / Conditionally Ready / Not Ready}
- **Estimated effort**: {T-shirt size with justification}
- **Key risks**: {top 2-3}
- **Blockers**: {count and brief description}

## Migration Strategy Rationale
{Why this strategy fits the workload and business drivers}

## Components and Waves
| Component | Technology | AWS Equivalent | Strategy | Complexity | Wave |
|-----------|-----------|----------------|----------|------------|------|
| {name} | {tech + version} | {service} | {7R} | {Low/Med/High} | {n} |

## Readiness by Pillar
| Pillar | Ready? | Key Gap | Action Needed |
|--------|--------|---------|---------------|
| Operational Excellence | ✅/⚠/❌ | {gap} | {action} |
| Security | ✅/⚠/❌ | {gap} | {action} |
| Reliability | ✅/⚠/❌ | {gap} | {action} |
| Performance Efficiency | ✅/⚠/❌ | {gap} | {action} |
| Cost Optimization | ✅/⚠/❌ | {gap} | {action} |
| Sustainability | ✅/⚠/❌ | {gap} | {action} |

## Risks and Blockers
| Risk / Blocker | Evidence | Level | Impact | Mitigation |
|----------------|----------|-------|--------|------------|
| {risk} | {file:line or statement} | {Critical/High/Medium/Low} | {impact} | {mitigation} |

## Pre-Migration Checklist
{What must be done before migration starts, ordered by priority}

## High-Level Migration Plan
- **Mobilize**: {landing zone, connectivity, tooling}
- **Migrate**: {waves, strategy, data volume, downtime window per wave}
- **Optimize**: {right-sizing, managed services, serverless, Graviton}

## AWS Services for Migration
{Relevant services: MGN, DMS, DataSync, Transfer Family, SCT, Direct Connect / VPN, Control Tower, etc.}

## Cost Comparison (rough)
| Category | Current (monthly) | AWS (monthly) | Delta | Basis |
|----------|-------------------|---------------|-------|-------|
| Compute / Storage / Network / Licensing / Operations | {est.} | {est.} | {delta} | {basis} |

## Next Steps
{Top 3-5 concrete actions to prepare this week}
```

## Step 7: Offer follow-up

After delivering the assessment, offer:

> Would you like me to:
> - Draw the dependency map or target architecture with the `aws-architecture-diagram` skill?
> - Build an AWS Pricing Calculator estimate of the target environment with the `pricing-estimate` skill?
> - Design the landing zone or hybrid connectivity?
> - Create a detailed data migration plan for a specific database?
> - Record the strategy decision as an ADR with the `architecture-decision-record` skill?

## Calibration Guidance

- Every blocker and risk needs evidence (code, configuration, or an explicit statement from the user). Don't flag "licensing risk" without checking the actual dependencies.
- Missing information is not proof of a problem. Mark runtime characteristics you cannot see (data volumes, network latency requirements) as `Cannot Determine` and say what would resolve them.
- A workload already containerized with CI/CD and IaC is largely ready. Focus on AWS-specific optimizations and data migration planning.
- For shared databases, always state the migration ordering constraint. It is the most common cause of migration complexity.
- Cost estimates from static analysis are rough. Say so and recommend the AWS Pricing Calculator for precision.
- Acknowledge migration-ready aspects (containerized, stateless, IaC exists), not only gaps.
