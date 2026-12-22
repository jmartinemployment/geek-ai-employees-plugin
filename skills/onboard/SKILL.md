---
name: onboard
description: One-step Day-1 onboarding for your AI employee team. Reads your website or workspace to build a real business-profile.md and workspace AGENTS.md automatically, checks connected tools, and puts your team to work with zero fake demo data.
---

# Day-1 Team Onboarding (`/onboard`)

Set up a new business workspace in one pass with zero fake demo data and zero intern questionnaires.

## Steps
1. **Discover the Business Automatically:**
   - Check the current workspace for an existing real `business-profile.md` or local website/product repos.
   - If the user provided a website URL, inspect it with `search_web` or available tools. If no website or company files exist anywhere, ask ONE question only: *"What is your website URL (or a 1-sentence summary of what you sell and where you operate)?"*
2. **Create Workspace Files (Zero Fake Demo Data & Zero Assumed Verticals):**
   - Create `business-profile.md` with the real company identity, brand architecture (how distinct revenue lines relate and any editorial/trust boundaries), verified target buyers (never invent trade verticals like plumbers or clinics), brand style guide path, existing keyword/competitor/audit research files, commercial policies (marking unconfirmed pricing/refunds as pending owner confirmation), legal/disclosure boundaries, live analytics baseline status, stop thresholds, offers, social profiles, and connected tools.
   - Create a lean `AGENTS.md` in the workspace root so every future conversation in this folder reads `business-profile.md` and `company-guardrails` automatically and routes tasks directly to `sales-marketing-agent` (Chase Funnel), `finance-agent` (Penny Ledger), `product-ops-agent` (Chip Link), or `chief-of-staff` (Della Gate) without questionnaires.
   - Ensure `data/` and `reports/` directories exist.
3. **Audit Live Connected Tools:**
   - Report which connected plugins and MCP tools are live right now versus waiting on sign-in in `Plugins -> Installed`.
4. **Confirm & Launch:**
   - Show a concise 1-screen summary of what you learned and offer the next command (`/sell`, `/books`, `/ops`, `/morning-brief`, or setting up `Automations`).
