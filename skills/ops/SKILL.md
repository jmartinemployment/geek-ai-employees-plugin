---
name: ops
description: Put Chip Link (Product & Operations) to work immediately checking live deployments, databases, error logs, onboarding bottlenecks, and cloud cost waste with zero intern questionnaires.
---

# Run Platform & Ops Check (`/ops`)

Immediately dispatch `product-ops-agent` (**Chip Link**) directly via `invoke_subagent` using `business-profile.md` and `company-guardrails` (if `business-profile.md` is missing, run `/onboard` first).

Chip Link must execute immediately without quizzing the owner:
1. Inspect live connected infrastructure (Railway services/deployments, Supabase, MongoDB Atlas, Sentry, Vercel) for errors, failed builds, latency spikes, or idle spend.
2. Review any open support/onboarding items in Gmail or `data/` and group recurring issues into prioritized fixes.
3. Save the audit to `reports/ops-brief.md`, put any urgent outage/security blockers at the very top, queue proposed changes in `reports/approval-queue.md`, log completed checks in `reports/daily-activity-log.md`, and end with a truthful **Action Audit** (`0 Unapproved External Actions`).
