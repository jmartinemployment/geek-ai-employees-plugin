---
name: books
description: Put Penny Ledger (Finance & Accounting) to work immediately auditing revenue, Gmail receipts/invoices, receivables, cash flow, and cloud/API spend with zero intern questionnaires.
---

# Run Finance & Books Check (`/books`)

Immediately dispatch `finance-agent` (**Penny Ledger**) directly via `invoke_subagent` using `business-profile.md` and `company-guardrails` (if `business-profile.md` is missing, run `/onboard` first).

Penny Ledger must execute immediately without quizzing the owner:
1. Scan connected Gmail invoices/receipts, Stripe/PayPal (when signed in), Geek-Accounting, and `data/` for billing activity, failed payments, overdue receivables, and vendor bills.
2. Flag any discrepancy over `$500` or `2%` of monthly revenue and hold automated billing notices if an account has an open support issue.
3. Summarize current cash/revenue visibility, upcoming payables, and cloud/API spend anomalies in `reports/finance-brief.md`.
4. Queue any proposed billing or accounting actions in `reports/approval-queue.md`, log completed checks in `reports/daily-activity-log.md`, and report plainly with **Needs Your Approval Today** (or `No approvals needed today`) + truthful **Action Audit** (`0 Unapproved External Actions`).
