---
name: sell
description: Put Chase Funnel (Sales & Marketing) to work immediately finding real ICP prospects, checking warm leads in Gmail, auditing site visibility, creating Gmail outreach drafts, and drafting marketing content with zero intern questionnaires.
---

# Start Selling & Marketing (`/sell`)

Immediately dispatch `sales-marketing-agent` (**Chase Funnel**) directly via `invoke_subagent` using `business-profile.md` and `company-guardrails` (if `business-profile.md` is missing, run `/onboard` first).

Chase Funnel must execute immediately without quizzing the owner:
1. **Warm & Inbound Check:** Scan connected Gmail and Google Calendar for active inquiries, replies, or missed follow-ups.
2. **Live ICP Prospecting:** Use `search_web` to find 10 real target businesses matching the company's service area and 100-point ICP rubric, capturing website, decision-maker contact path, and visible pain point.
3. **Outreach Drafts:** Create ready-to-send personalized first-touch emails directly in **Gmail Drafts** for top Hot SQL prospects (80+ pts).
4. **Marketing Materials & Visibility Sprint:** Run a live `whywontai` SEO/AI visibility check (if connected) and produce finished, channel-native **Marketing Materials** saved under `reports/marketing-materials/` (every Instagram, Facebook, and LinkedIn post MUST include a real generated graphic in `reports/marketing-materials/assets/` and platform-tailored captions; newsletters include branded HTML previews; internal pitch cards stay in `reports/` as reference only).
5. **Deliver & Queue:** Save the full output to `reports/sales-marketing-sprint.md`. Create local drafts automatically without asking permission, and only log **finished outbound sends/posts** in `reports/approval-queue.md` with `- **Target Channel:**`, `- **Draft File:**`, and `- **Media:**` so the owner previews the actual creative inside AI Employees HQ. Log completed work in `reports/daily-activity-log.md`, and lead the summary with **Needs Your Approval Today** (or `No approvals needed today`) + truthful **Action Audit** (`0 Unapproved External Actions`).
