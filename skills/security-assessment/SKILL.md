---
name: "security-assessment"
description: "Deep-dive security posture assessment against the Well-Architected Security pillar, covering identity, detection, infrastructure protection, data protection, and incident response. Use when the user asks for a security review, security assessment, IAM audit, compliance check, or wants to evaluate their AWS security posture."
license: "MIT"
metadata:
  author: "João Gaioso"
  version: "1.1.0"
---

# Security Assessment

## Prerequisites Checklist

- [ ] Architecture overview available (services, accounts, network topology)
- [ ] Compliance requirements identified (SOC2, HIPAA, PCI-DSS, FedRAMP, GDPR, etc.)
- [ ] Current security tooling known (GuardDuty, Security Hub, WAF, etc.)
- [ ] AWS account structure understood (single account vs multi-account, Organizations)

## Step 1: Gather context

Ask the user:

> What workload or AWS environment would you like me to assess for security? Please share:
> - **Architecture overview** (services, accounts, network topology)
> - **Code or IaC to analyze** (IAM policies, security groups, CloudFormation/Terraform/CDK), if available
> - **Compliance requirements** (SOC2, HIPAA, PCI-DSS, FedRAMP, GDPR, etc.)
> - **Current security tooling** (GuardDuty, Security Hub, WAF, etc.)
> - **Known concerns** (optional)

If context is already provided, proceed directly. If code or IaC is available, analyze it and record the file and line for anything you will cite. Then present a short summary of what you found and wait for the user to confirm before assessing. Skip this checkpoint when the workload was only described verbally.

### Evidence rule

Base every finding on explicit evidence: a file and line, a configuration value, or something the user stated. Absence of information is not evidence of absence. If a control is not covered by the code or description, mark it **Cannot Determine** and state what would resolve it (for example, IAM Access Analyzer results or the CloudTrail configuration).

## Step 2: Assess Identity and Access Management

Evaluate:
- Is there a centralized identity provider? (IAM Identity Center, federation)
- Are IAM policies following least privilege? (wildcards, overly broad permissions)
- Are service roles scoped per function?
- Is MFA enforced for human access?
- Are long-lived credentials eliminated? (access keys vs roles)
- Is cross-account access managed via Organizations and SCPs?

## Step 3: Assess Detection and Monitoring

Evaluate:
- Is CloudTrail enabled in all regions with log file validation?
- Is GuardDuty active with findings routed to a response workflow?
- Is Security Hub aggregating findings across accounts?
- Are VPC Flow Logs, DNS logs, and S3 access logs enabled?
- Are security-relevant CloudWatch alarms configured? (root login, unauthorized API calls)
- Is there automated alerting for configuration drift? (Config Rules)

## Step 4: Assess Infrastructure Protection

Evaluate:
- Are VPCs segmented with private subnets for workloads?
- Are security groups and NACLs following deny-by-default?
- Is traffic inspected? (Network Firewall, WAF, Shield)
- Are public endpoints minimized and protected?
- Are compute resources hardened? (patching, SSM Session Manager instead of SSH, IMDSv2, no privileged containers, image scanning)
- Is there protection against DDoS? (Shield Advanced, CloudFront)

## Step 5: Assess Data Protection

Evaluate:
- Is encryption at rest enabled for all data stores? (KMS, default keys vs CMKs)
- Is encryption in transit enforced? (TLS 1.2+, certificate management)
- Is sensitive data classified and tagged?
- Are backup and recovery mechanisms in place?
- Is data access audited?
- Are secrets managed properly? (Secrets Manager or Parameter Store SecureString — not environment variables, not hardcoded credentials, not config files)

## Step 6: Assess Incident Response

Evaluate:
- Is there a documented incident response plan?
- Are forensic capabilities available? (isolated accounts, snapshot automation)
- Are there automated containment actions? (Lambda remediation, Step Functions)
- Is there a process for post-incident review?
- Are game days or tabletop exercises conducted?

## High-risk patterns to check

When code or IaC is available, check these explicitly. Each one that matches is a finding with its evidence:
- IAM policies with `"Action": "*"` or `service:*` combined with `"Resource": "*"`, or `*` principals without conditions
- S3 buckets without Block Public Access, with public ACLs, or with `"Principal": "*"` policies
- RDS, EBS, S3, or DynamoDB storage without encryption at rest, and KMS keys without rotation
- Secrets in code, committed `.env` files, or plaintext Lambda/ECS environment variables
- Security groups open to `0.0.0.0/0` on ports other than 80/443, especially SSH (22) and RDP (3389)
- TLS below 1.2 or weak ciphers (RC4, DES, 3DES), expired or self-signed certificates in production
- Databases or internal services in public subnets
- EC2 with IMDSv1 enabled, containers in privileged mode, no container image scanning

## Step 7: Produce findings

Output:

```markdown
# Security Assessment: {Workload Name}

## Summary
- **Compliance scope**: {frameworks}
- **Findings**: {X} Critical, {Y} High, {Z} Medium, {W} Cannot Determine
- **Strengths**: {2-3 controls already in place}

## Critical Findings
{Each: what's wrong, evidence (file:line or user statement), why it matters, how to fix it, AWS service/feature to use, and a short **Fix:** snippet}

## High Findings
{Same format}

## Medium Findings
{Each: what's wrong, evidence, why it matters, how to fix it}

## Cannot Determine
{Each: the control, why it is unclear, and the artifact or answer needed to decide}

## Security Scorecard
| Domain | Score | Key Gap |
|--------|-------|---------|
| Identity & Access | {1-5} | {gap} |
| Detection | {1-5} | {gap} |
| Infrastructure Protection | {1-5} | {gap} |
| Data Protection | {1-5} | {gap} |
| Incident Response | {1-5} | {gap} |

## Compliance Mapping
{Only if frameworks were specified: map findings to the relevant SOC2/HIPAA/PCI-DSS controls}

## Remediation Roadmap
{Prioritized actions: quick wins first, then foundational improvements}
```

For Critical and High findings, the **Fix:** snippet is minimal and ready to copy. Use the workload's IaC dialect, or AWS CLI commands when there is no IaC. It appears in the report only. Do not apply it to the user's code.

## Step 8: Offer follow-up

After delivering the report, offer to turn the Critical and High findings into ongoing controls (IaC checks in CI, Config rules, SCPs) with the `wa-guardrails` skill, so the same gaps cannot return.

## Calibration Guidance

- TLS below 1.2 is always Critical. Weak ciphers are always High.
- Leave severity blank for Cannot Determine items. Never turn uncertainty into a Critical or High finding.
- Do not manufacture Critical findings for a well-built workload. A workload with least-privilege roles, encryption everywhere, and centralized logging should mostly produce Medium findings and improvements.
- Match strictness to the stated compliance scope and data sensitivity.
- Score a domain only when there is evidence for it. Use `N/D` for domains you cannot assess, and say what is missing.
- Acknowledge strengths. A mature workload should feel validated, not only criticized.
