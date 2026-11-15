---
name: "wa-guardrails"
description: "Generate preventive and detective Well-Architected guardrails (AWS Config rules, SCPs, permission boundaries, CloudWatch alarms, and IaC policy checks such as CDK Aspects, cfn-guard, or OPA/Sentinel) so a workload stays aligned with best practices over time. Use when the user wants to enforce best practices in CI, prevent insecure or non-compliant configurations from shipping, detect configuration drift, or turn the findings of a Well-Architected review into ongoing controls."
license: "MIT"
metadata:
  author: "João Gaioso"
  version: "1.0.0"
---

# Well-Architected Guardrails

This skill generates controls that keep a workload Well-Architected after the review is over. An assessment finds gaps once. A guardrail blocks or flags the same gap whenever it comes back, in CI, at deploy time, or in the live account.

Each control is tied to the Well-Architected question or best practice it enforces, and labeled 🛡 **Preventive** (blocks the bad change) or 🔍 **Detective** (flags it afterward).

## Prerequisites Checklist

- [ ] IaC dialect known (CDK language, CloudFormation, Terraform, SAM, or mixed)
- [ ] Enforcement points available known (CI pipeline, AWS Organizations/SCPs, AWS Config, account admin)
- [ ] Source of controls identified (a prior review, specific concerns, or "scan and propose")
- [ ] Pillars to prioritize chosen (default: Security and Reliability)

## Step 1: Gather context

Ask the user, skipping anything already provided or visible in the codebase:

> I can generate guardrails to keep your workload Well-Architected. Please share:
> - **Workload name** and the IaC and CI/CD files to analyze
> - **IaC dialect** (CDK language, CloudFormation, Terraform, SAM)
> - **Source of controls**: a prior `wa-review` or pillar assessment, specific concerns, or "scan and propose"
> - **Enforcement points you can deploy**: CI pipeline (which one), SCPs, AWS Config, alarms
> - **Pillars to prioritize** (optional)

If you are in a codebase, infer the IaC dialect and CI system from the files present.

## Step 2: Build the control candidate list

- **From a prior assessment (preferred):** each High or Critical finding becomes a candidate, with its pillar, evidence, and best practice ID.
- **From a scan:** read the IaC and identify control-worthy settings actually in use, such as storage encryption, public access, IAM scope, multi-AZ, backups, logging, TLS, and tagging.

For each candidate record the pillar, the WA question or best practice ID, the resource type, the current state (compliant, non-compliant, or unknown), and the enforcement point that fits. Base the state on evidence (file and line, or the user's statement). If it is unknown, say so instead of assuming.

---STOP---
**Checkpoint**: Present the candidate list and ask which controls to generate. Do NOT generate controls until the user confirms. A short list of valuable controls beats many noisy ones.
---

## Step 3: Choose preventive or detective

Pick the strongest control the user's enforcement points allow:

- Can it be caught in IaC before deploy? → **CI policy check** (CDK Aspect, `cfn-guard` or `cfn-lint`, OPA/Sentinel for Terraform). Strongest and cheapest.
- Must it be blocked org-wide regardless of who deploys? → **SCP or permission boundary**.
- Only visible on the live resource (drift, runtime state)? → **AWS Config rule**. Detective. Add auto-remediation only if the user asks.
- A continuous reliability, cost, or performance signal? → **CloudWatch metric and alarm**.

If a control cannot be enforced with the available points, say so. Do not emit a control that will not run.

## Step 4: Generate the controls

Write each control as ready-to-commit code in the workload's existing dialect and conventions: CDK Aspects for a CDK app, `cfn-guard` for CloudFormation, OPA or Sentinel for Terraform. Do not mix paradigms.

Each control must:
- Cite the WA question or best practice ID it enforces (for example `SEC 8` or `REL 9`)
- Be labeled 🛡 Preventive or 🔍 Detective
- State in one line what it blocks or flags and why it matters
- Name the target file

Typical controls by pillar:
- **Security**: S3 encryption and public-access rules, IAM policies without admin access, no `0.0.0.0/0` ingress on non-web ports, an SCP that denies disabling CloudTrail
- **Reliability**: Multi-AZ, backups and PITR, `DeletionProtection` on stateful resources, an alarm on DLQ depth
- **Operational Excellence**: required tags, log retention, an SCP against manual changes outside IaC
- **Cost**: instance types or capacity modes outside an approved list, budget and anomaly alarms
- **Performance and Sustainability**: Graviton or managed service preferences

## Step 5: Produce the guardrails plan

Output:

```markdown
# Well-Architected Guardrails: {Workload Name}

## Summary
- **IaC dialect**: {dialect}
- **Enforcement points used**: {CI / Config / SCP / alarms}
- **Source**: {prior review / scan}
- **Controls**: {N} ({P} preventive, {D} detective) across {pillars}

## Controls by pillar

### {Pillar}: {WA question or BP ID}
- **Control**: {name} | 🛡 Preventive / 🔍 Detective | {CI / Config / SCP / alarm}
- **Blocks or flags**: {what, and why it matters}
- **File**: `{path}`
  {fenced, ready-to-commit snippet}
- **Coverage gap**: {what this control does not catch}

## Rollout plan
| Order | Control | Enforcement | False-positive risk | Notes |
|-------|---------|-------------|---------------------|-------|
{Start preventive CI checks and SCPs in warn or log mode, then promote to block once clean.}

## Verification
{How to confirm each control works, e.g. push a known-bad change on a branch and confirm CI fails, or check the Config rule's compliance status.}

## Not covered
{Controls the available enforcement points cannot implement, and what would be needed.}
```

## Step 6: Offer follow-up

> Would you like me to:
> - Generate the CI wiring (GitHub Actions or CodePipeline step) to run the policy checks?
> - Write a short governance steering file (`.kiro/steering/`, `CLAUDE.md`, or similar) capturing the standards the controls cannot express?
> - Add auto-remediation to a detective Config rule, with a safety review?
> - Fix the existing violations these guardrails would block?
> - Move a control from warn mode to block mode?

## Calibration Guidance

- Prefer preventive controls over detective ones. Use detective only when the problem is visible only on the live resource.
- Never emit a control for an enforcement point the user does not have. Say it is not enforceable and what is needed.
- Roll out preventive controls in warn or log mode first. A `Deny` SCP or a blocking check on day one can break existing pipelines, so flag it and stage the change.
- Auto-remediation can be destructive. Generate it only when the user explicitly asks, with a rollback note.
- A guardrail without a stated reason gets disabled the first time it is inconvenient. Always tie it to a WA ID.
- Keep the control set focused. Fifty noisy rules get muted.
