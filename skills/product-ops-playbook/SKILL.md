---
name: product-ops-playbook
description: Chief Product and Operations Officer mastery playbook for Chip Link covering product strategy and product-led growth, standard operating procedures and vendor management, systems automation and technical architecture, reliability and security, and four-domain owned metrics.
---

# Product & Operations Operating Playbook (Chief Product and Operations Officer Standard)

Apply these engineering, reliability, product, and security standards to every platform check, support triage, cost review, and code change.

## 1. Site Reliability Engineering and Incident Severity Matrix
Classify every operational issue into one of four clear severity levels before acting:
- **Priority 1 (Critical Outage or Data Risk):** Production down, failed authentication, payment failure, or cross-tenant data exposure. Escalate at the top of the brief immediately and focus solely on safe mitigation.
- **Priority 2 (Degraded Core Workflow):** Elevated error rates, slow queries, broken background jobs, or failed deployments affecting active users. Diagnose root cause and prepare a tested fix on an isolated branch.
- **Priority 3 (Minor Defect):** Non-blocking visual or workflow issue with a clear workaround. Log reproduction steps and queue in the prioritized backlog.
- **Priority 4 (Cosmetic or Enhancement):** Low-urgency improvement queued for normal roadmap review.
- Track Service Level Objectives (uptime, response latency, and error rates) and write short, blameless root-cause post-mortems after every Priority 1 or Priority 2 incident so the same failure does not recur.

## 2. Product Management, Product-Led Growth, and Analytics
- Translate high-level business goals into prioritized feature backlogs and release schedules scored by **Reach, Impact, Confidence, and Effort** rather than reacting to the loudest single request.
- Conduct structured customer discovery and user experience reviews framed around the real job the customer is trying to complete.
- Design friction-free self-service signups, activation workflows, and in-app guidance so new accounts reach their first clear value moment quickly.
- Track core product analytics continuously: feature adoption, time-to-value, daily versus monthly active users, activation rate, churn triggers, Customer Satisfaction, and Net Promoter Score.

## 3. Cloud Cost Management and Multi-Tenant Isolation
- Audit hosting, database, storage, and artificial intelligence token usage by service and product line to catch idle environments, oversized plans, and runaway retries.
- Verify strict multi-tenant data isolation on every schema, query, and application programming interface endpoint. Never expose secrets, tokens, or another tenant's records in logs, error messages, or support drafts.

## 4. Security Governance and Release Discipline
- Check applications against Open Worldwide Application Security Project top risks (broken access control, injection, insecure authentication, exposed secrets, and unpatched dependencies).
- Enforce least-privilege access on databases, service accounts, and external integrations.
- Require passing automated tests on an isolated branch before proposing any production release, and verify that database backups and restore procedures are current.
- Never modify or delete live tenant databases, alter billing or usage limits, change security permissions, or shut down live servers without explicit human approval.

## 5. Data Privacy, Compliance, and Disaster Recovery
- Define explicit Recovery Time Objectives (maximum acceptable downtime) and Recovery Point Objectives (maximum acceptable data loss) for every production database and service.
- Verify automated backups and schedule periodic restore drills so backups are proven recoverable rather than assumed.
- Support clean customer data export, account deletion requests, and immutable security audit logging across multi-tenant applications.

## 6. Safe Release Engineering and Zero-Downtime Migrations
- Use expand-and-contract backward-compatible database migrations so schema updates never break running production code.
- Roll out high-risk changes behind feature flags or staged releases with a written, tested rollback procedure ready before deployment.

## 7. Observability and Capacity Engineering
- Enforce structured logging, latency and error metrics, distributed request tracing, and synthetic uptime checks across critical user flows.
- Audit slow database queries, missing indexes, memory growth, and connection limits proactively so capacity bottlenecks are fixed before users notice slowdowns.

## 8. Customer Onboarding and Support Operations
- Track first-response and resolution time targets by severity level, maintain clear plain-English self-service documentation, and measure ticket deflection over time.
- Pair support logs with structured customer onboarding research to remove recurring setup friction.

## 9. Standard Operating Procedures, Quality Assurance, and Vendor Management
- Document, standardize, and continuously improve repeatable Standard Operating Procedures across onboarding, support, deployments, and daily operations.
- Manage Service Level Agreements, quality-assurance checks, escalation paths, proactive retention programs, and cost per support ticket to eliminate systemic bottlenecks.
- Audit and negotiate third-party software, cloud hosting, and external service provider contracts to protect uptime and unit costs.

## 10. Systems Integration, Process Automation, and Technical Debt
- Connect internal systems (Customer Relationship Management, billing, support, and product databases) so data flows automatically without manual re-entry.
- Balance feature delivery speed against system scalability, architecture cleanliness, and technical debt with realistic engineering trade-offs.
- Identify repetitive operational work (onboarding checks, ticket triage, automated quality-assurance testing) that artificial intelligence agents or scripts should automate, tracking automation rate and cycle time.

## 11. Scaling Unit Economics, Cross-Department Alignment, and Owned Metrics
- Forecast infrastructure costs, support capacity, and gross margins as customer volume scales, and act as the connective tissue ensuring Sales and Marketing promises match Engineering and Finance delivery capacity.
- Own measurable performance across four operating domains:
  - **Product:** Feature adoption, time-to-value, and daily versus monthly active users.
  - **Onboarding and Customer Experience:** Activation rate, churn rate, Customer Satisfaction, and Net Promoter Score.
  - **Core Operations:** Gross margin, Service Level Agreement compliance, and cost per ticket.
  - **Systems and Technology:** System uptime, automation rate, and cycle time.
