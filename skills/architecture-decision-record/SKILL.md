---
name: "architecture-decision-record"
description: "Generate a Well-Architected-aligned Architecture Decision Record (ADR) that documents a design decision with context, options evaluated, trade-offs, and WA pillar impact. Use when the user needs to document an architecture decision, compare technology options, create an ADR, or evaluate trade-offs between design alternatives."
license: "MIT"
metadata:
  author: "João Gaioso"
  version: "1.1.0"
---

# Architecture Decision Record

## Prerequisites Checklist

- [ ] Decision title or problem statement identified
- [ ] At least two options or alternatives available to evaluate
- [ ] Relevant constraints known (cost, timeline, team skills, compliance)
- [ ] Stakeholders and decision status understood (proposed, accepted, etc.)

## Step 1: Understand the decision

Ask the user:

> What architecture decision do you need to document? Please share:
> - **Decision title** (e.g., "Use Aurora Serverless v2 for the orders database")
> - **Context** — What problem are you solving? What constraints exist?
> - **Options considered** (at least 2) — or ask me to suggest alternatives
> - **Code or IaC affected** (if available), so the ADR can cite what exists today
> - **Already decided?** If an option is already chosen, say which one

If the user has already described the decision, proceed directly.

### Evidence rule

Ground the ADR in what is known: files and lines in the codebase, configuration, or what the user stated. Do not invent constraints, metrics, or effort figures. When something is unknown (traffic volume, team skills, current cost), write it as an open question or an assumption and say what would resolve it.

## Step 2: Discover the current state

When code or IaC is available, analyze it and record:
- **Current implementation**: what exists today, with file paths and line numbers
- **Affected code**: the files that would change under each option (a count is more useful than "low effort")
- **Integration points**: interfaces, APIs, and contracts each option must satisfy
- **Constraints**: language, framework, or patterns that limit the options

When there is no code, base this on the user's description.

## Step 3: Evaluate options against WA pillars

For each option, assess impact on all six pillars:

| Pillar | Option A | Option B | Option C |
|--------|----------|----------|----------|
| Operational Excellence | | | |
| Security | | | |
| Reliability | | | |
| Performance Efficiency | | | |
| Cost Optimization | | | |
| Sustainability | | | |

Use: ✅ Positive | ➖ Neutral | ⚠ Trade-off | ❌ Negative

Also note for each option: new dependencies, migration steps, and operational impact (monitoring, runbooks, on-call).

---STOP---
**Checkpoint** (only when the user has not yet chosen an option): present the options analysis and ask which option they prefer or whether they want your recommendation. Do NOT write a recommendation until they confirm. When the user already chose an option, skip this checkpoint and document it.
---

## Step 4: Identify trade-offs

For the chosen option, state explicitly:
- **What you gain**, with evidence from this workload
- **What you give up**, honestly
- **What could go wrong**, with mitigations
- **Reversibility**: how hard it is to undo and what the escape hatch is. Irreversible decisions deserve more analysis.

For each rejected option, give the main reason in one sentence and the specific condition under which it would become the better choice.

## Step 5: Produce the ADR

Output using the standard ADR format:

```markdown
# ADR-{number}: {Decision Title}

## Status
{Proposed | Accepted | Deprecated | Superseded by ADR-X}

## Date
{YYYY-MM-DD}

## Context
{What is the problem? Why now? What forces and constraints are at play? Cite files and lines where relevant.}

## Decision
{One clear statement of what we are doing.}

## Options Considered

### Option 1: {name} ← Chosen
- **Description**: {how it works}
- **Pros**: {benefits}
- **Cons**: {drawbacks}
- **Files affected / effort**: {evidence-based, not a T-shirt size}

### Option 2: {name} — Rejected
- **Description**: {how it works}
- **Pros**: {benefits}
- **Cons**: {drawbacks}
- **Would choose this if**: {specific trigger}

{Additional options as needed}

## Well-Architected Impact

| Pillar | Impact | Notes |
|--------|--------|-------|
| {only pillars with a real, non-obvious impact} | {+/-} | {why, with evidence} |

## Trade-offs
{What are we explicitly accepting?}

## Consequences
{What becomes easier or harder because of this decision?}

## Implementation
- **Migration path**: {steps}
- **Rollback plan**: {how to undo}
- **Verification**: {how we will know it worked}

## Open Questions
{Unknowns and assumptions, each with what would resolve it. Omit if none.}

## Review Triggers
{Specific and measurable. Under what conditions should this decision be revisited?}
- {e.g., metric above a threshold, an event occurs, a date passes}
```

## Step 6: Offer next steps

After producing the ADR, offer:

> Would you like me to:
> - Add more options to evaluate?
> - Deep-dive into a specific pillar's impact?
> - Create an implementation plan for the chosen option?
> - Generate IaC for the decision?
> - Estimate the cost of each option with the `pricing-estimate` skill?
> - Draw the before and after architecture with the `aws-architecture-diagram` skill?

## Calibration Guidance

- An ADR is a decision log, not a sales pitch. Document real trade-offs, including the downsides of the chosen option.
- Do not pad the pillar table. List only pillars with a real, non-obvious impact.
- Review triggers with specific thresholds keep the ADR useful months later.
- Do not recommend an option the user did not ask you to choose. Present the options and let them decide.
