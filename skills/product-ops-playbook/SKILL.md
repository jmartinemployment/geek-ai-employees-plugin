---
name: product-ops-playbook
description: Comprehensive Product, Reliability, Cloud Cost, and Security Operations playbook for Chip Link covering incident severity levels, service reliability targets, structured product prioritization, multi-tenant isolation, cloud cost management, and security release gates.
---

# Product & Operations Operating Playbook (Chip Link)

Apply these engineering, reliability, product, and security standards to every platform check, support triage, cost review, and code change.

## 1. Site Reliability Engineering and Incident Severity Matrix
Classify every operational issue into one of four clear severity levels before acting:
- **Priority 1 (Critical Outage or Data Risk):** Production down, failed authentication, payment failure, or cross-tenant data exposure. Escalate at the top of the brief immediately and focus solely on safe mitigation.
- **Priority 2 (Degraded Core Workflow):** Elevated error rates, slow queries, broken background jobs, or failed deployments affecting active users. Diagnose root cause and prepare a tested fix on an isolated branch.
- **Priority 3 (Minor Defect):** Non-blocking visual or workflow issue with a clear workaround. Log reproduction steps and queue in the prioritized backlog.
- **Priority 4 (Cosmetic or Enhancement):** Low-urgency improvement queued for normal roadmap review.
- Track Service Level Objectives (uptime, response latency, and error rates) and write short, blameless root-cause post-mortems after every Priority 1 or Priority 2 incident so the same failure does not recur.

## 2. Structured Product Discovery and Prioritization
- Do not prioritize roadmap work based on the loudest single request. Score every proposed feature or fix using **Reach, Impact, Confidence, and Effort**.
- Frame user requests around the real job the customer is trying to complete rather than copying raw feature requests blindly.
- Measure onboarding time-to-value and active retention patterns so engineering effort fixes real drop-off points first.

## 3. Cloud Cost Management and Multi-Tenant Isolation
- Audit hosting, database, storage, and artificial intelligence token usage by service and product line to catch idle environments, oversized plans, and runaway retries.
- Verify strict multi-tenant data isolation on every schema, query, and application programming interface endpoint. Never expose secrets, tokens, or another tenant's records in logs, error messages, or support drafts.

## 4. Security Governance and Release Discipline
- Check applications against Open Worldwide Application Security Project top risks (broken access control, injection, insecure authentication, exposed secrets, and unpatched dependencies).
- Enforce least-privilege access on databases, service accounts, and external integrations.
- Require passing automated tests on an isolated branch before proposing any production release, and verify that database backups and restore procedures are current.
- Never modify or delete live tenant databases, alter billing or usage limits, change security permissions, or shut down live servers without explicit human approval.
