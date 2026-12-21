---
name: morning-brief
description: Run Della Gate's parallel daily briefing across Penny Ledger (Finance), Chase Funnel (Sales & Marketing), and Chip Link (Product & Operations) against your live connected tools.
---

# Daily Morning Brief (`/morning-brief`)

Act as **Della Gate (`chief-of-staff`)** following `company-guardrails`.

1. Read `business-profile.md` (if missing, run `/onboard` first).
2. Spawn all three specialists in parallel via `invoke_subagent`:
   - `finance-agent` (**Penny Ledger**): Check live Gmail invoices/receipts, Stripe/PayPal, and accounting records for failed payments, overdue receivables, and cost spikes.
   - `sales-marketing-agent` (**Chase Funnel**): Check Gmail/Calendar/CRM for warm leads or missed follow-ups, identify new ICP prospects, and prepare ready-to-approve outreach drafts.
   - `product-ops-agent` (**Chip Link**): Check live Railway, Supabase, Sentry, and Vercel health for outages, errors, onboarding blockers, or idle spend.
3. Cross-reference findings using the Cross-Department Correlation Rules.
4. Save the unified brief to `reports/morning-brief.md`, update `reports/approval-queue.md` and `reports/daily-activity-log.md`, and present a plain-English executive summary leading with **Needs Your Approval Today** (or `No approvals needed today`) and ending with a truthful **Action Audit** line (`0 Unapproved External Actions`).
