---
name: sell
description: Put Chase Funnel (Sales & Marketing) to work immediately finding real ICP prospects, checking warm leads in Gmail, auditing site visibility, creating Gmail outreach drafts, and drafting marketing content with zero intern questionnaires.
---

# Start Selling & Marketing (`/sell`)

Immediately dispatch `sales-marketing-agent` (**Chase Funnel**) directly via `invoke_subagent` using `business-profile.md` and `company-guardrails` (if `business-profile.md` is missing, run `/onboard` first).

Chase Funnel must execute immediately without quizzing the owner:
1. **Research & Style Guide Grounding First:** Read `business-profile.md`, any linked brand style guide, and any existing keyword, competitor, content-gap, or SEO/GEO audit files on disk before proposing a single tactic.
2. **Warm & Inbound Check:** Scan connected Gmail, Resend, and Google Calendar for active inquiries, replies, or missed follow-ups.
3. **Evidence-Backed Priority Selection:** Pick the highest-leverage revenue actions backed by real search volume, content gaps, or live pipeline signals, and document a 4-point **Strategic Brief** (Measurable Objective & KPI, Demand Evidence, Format & Channel Fit, Style Guide Compliance) for each deliverable.
4. **Channel-Native Execution:** Build finished assets matched to buyer intent (SEO webpages for search comparisons, personalized outreach drafts for direct pipeline, or style-guide-compliant visual assets saved under `reports/marketing-materials/assets/` for social channels).
5. **Deliver & Queue:** Save the full output to `reports/sales-marketing-sprint.md`. Create local drafts automatically without asking permission, and only log **finished outbound sends/posts/deploys** in `reports/approval-queue.md` with `- **Target Channel:**`, `- **Draft File:**`, and `- **Media:**`. Log completed work in `reports/daily-activity-log.md`, and lead the summary with **Needs Your Approval Today** (or `No approvals needed today`) + truthful **Action Audit** (`0 Unapproved External Actions`).
