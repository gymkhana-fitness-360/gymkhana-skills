---
name: doc-product
version: "1.0.0"
description: >-
  Generate public operator documentation for Fitness360 — gym owners, managers, and front-desk staff.
  Slash command /doc-product. Output goes to gymkhana-cloud docs/product/ for www.gymkhana.fit/docs.
compatibility: "Fitness360 product repo (../product or vendor/product); gymkhana-cloud for publishing"
argument-hint: "[generate|outline|section <name>]"
allowed-tools: "shell read write strreplace glob grep"
---

# Fitness360 operator documentation skill

Generate **public-facing product documentation** for gym owners, managers, and front-desk staff who use the Fitness360 dashboard daily.

**Out of scope for this skill:** Inngest internals, env var lists, file paths in operator copy, contributor ADRs, API reference, internal runbooks, GymFlo legacy naming, OpenWA.

**Companion prompts (do not mix into operator output):**
- Developer / self-host: `gymkhana-cloud/docs/DOCUMENTATION_PROMPT_DEVELOPER.md`
- Internal maintainer: `gymkhana-cloud/docs/internal/DOCUMENTATION_PROMPT_INTERNAL.md`

---

## Before writing

1. **Read code from the product repo only** — `../product` (workspace) or `vendor/product` (from cloud). Never infer behavior from cloud marketing mocks or playground.
2. Run the research checklist in `DOCUMENTATION_PROMPT_INTERNAL.md` (or the abbreviated list below).
3. **Do not invent features.** If admin-only, WIP, or OSS-gapped, say so with **Admin only** / **Note** callouts.
4. Cross-check [`product/docs/FEATURE_PARITY.md`](../../product/docs/FEATURE_PARITY.md) for GA vs planned.

---

## Branding (mandatory)

| Use | Do not use in operator docs |
|-----|------------------------------|
| **Fitness360** (or `{APP_NAME}` / white-label via `NEXT_PUBLIC_APP_NAME`) | GymFlo (legacy codename) |
| **Gymkhana** only when linking to `www.gymkhana.fit/docs` or `/docs/updates` | Gymkhana in simulated in-app UI labels |
| ₹, IST timezone, WhatsApp-first | Undocumented implementation jargon (Inngest, Prisma, etc.) |

Tone: clear, operational, confident. Plain English. Define jargon once in the glossary.

---

## Output location

Write markdown to **`gymkhana-cloud/docs/product/`**:

```
cloud/docs/product/
  README.md                 # hub index
  01-getting-started.md
  02-daily-operations.md
  03-renewals-retention.md
  04-configuration.md
  05-glossary.md
  06-faq.md
  whatsapp-lifecycle-templates.md   # extend existing — do not duplicate
```

After adding pages, remind the human to register routes in `cloud/src/components/docs/DocsLayout.tsx` (`DOC_LINKS`) and link topic cards in `ProductDocsSection.tsx`.

Use `[[SCREENSHOT: description]]` where UI screenshots would help.

Target length: **8,000–15,000 words** total across files (depth over breadth).

---

## Product summary (verify against `product/` code)

Fitness360 manages:

- **Members** — profiles, phone, join date, GYM + PT memberships, photos
- **Leads** — CRM, follow-ups, convert to member
- **Payments** — recording fees, auto-creating/extending memberships, bills/receipts
- **Attendance** — QR check-in, walk-ins, trials, heatmap
- **Renewals & overdue** — pipeline, kanban, chase panel
- **Reminders** — lifecycle WhatsApp templates + manual send from member/renewals list
- **Campaigns** — segment-based WhatsApp (`expiring_this_week`, `overdue`, `lapsed_30d`, `all_active`)
- **Bills** — generate, print, WhatsApp bill messages
- **Staff** — ADMIN vs Employee (SUB_ADMIN), trainers, tasks
- **Settings** — session timeout, notifications, plans, WhatsApp lifecycle templates, Meta WABA
- **Analytics / finances** — dashboard, cashflow, salaries & expenses, supplements (GST)
- **Fitness** — workouts, challenges, classes
- **Agent workspace** — goals, approvals, gym facts (admin-oriented)
- **Marketplace** — optional integrations (Razorpay, WhatsApp, etc.)

**Critical business rules (document behavior, not source files):**

- Membership/payment **dates are calendar dates in IST**, not raw timestamps
- **Active membership + payment:** extend from the day after current end date (no lost days)
- **Expired / no membership + payment:** new period starts from payment date
- **Member Protection** (optional, off by default in OSS): reserved IDs `MEM-001…`, `MEM000`/`MEMXXX` — limited edits when enabled
- Duplicate payment detection: amount tolerance (₹2) and IST calendar-day proximity (3 days)
- Plans: **GYM** vs **PT**, durations, prices; names may include internal labels like “(Default)” — cleaned in member-facing WhatsApp text

**Roles:**

- **ADMIN** — full access: employees, trainers, settings, tasks, assume-employee preview
- **Employee (SUB_ADMIN)** — operational access; Admin nav hidden; default read-only with per-user `canEdit*` overrides
- **Account roles** (when active): OWNER/ADMIN/STAFF via account membership — document alongside legacy roles

---

## Document structure

### Part 1 — Getting started (Admin + Employee)

- What Fitness360 is and who uses it
- Logging in, session timeout (admin vs employee)
- Navigation overview (sidebar sections)
- Admin vs Employee permission matrix (table)
- “Assume employee view” (admin preview mode)

### Part 2 — Daily operations (Employee-focused)

For each area: **Purpose → Who can access → Step-by-step → Tips → Common mistakes**

- **Members** — search, add, detail, renew, WhatsApp reminder, member protection
- **Leads** — pipeline, follow-ups, convert
- **Payments** — record, membership side-effects, edit constraints
- **Attendance** — check-in, overdue/expired badges
- **Tasks** — staff-visible vs admin task inbox
- **Bills** — generate, print, send on WhatsApp
- **Supplements / finances / classes** — document what exists in dashboard

### Part 3 — Renewals & retention (Admin-focused sections marked)

- Renewals dashboard — read, bulk actions, chase panel
- Overdue — grace vs expired, resolution
- Reminders hub — history, unpaid queue
- Lifecycle automation — which messages send automatically vs manual; **OSS gap:** full automated approve→send queue may not be in self-hosted OSS
- Editable WhatsApp templates — Settings → Notifications; 9 types; placeholders `{{name}}`, `{{plan}}`, `{{expiryDate}}`, `{{daysLeft}}`, `{{n}}`, `{{daysWord}}`, `{{checkInDate}}`
- **Campaigns** — segments (not legacy GymFlo win-back presets)
- WA history — audit sent messages

### Part 4 — Configuration (Admin-only)

- Settings → Team & access
- Settings → Session
- Settings → Notifications (WABA, lifecycle templates)
- Settings → Plans
- Settings → Action logs / Error logs
- Settings → AI & MCP (integrator tools for staff automation)

### Part 5 — Concepts glossary

membership period, plan type, overdue, grace, renewal already paid, lifecycle reminder type, template placeholder, duplicate payment protection, IST date

### Part 6 — FAQ (minimum 20 questions)

Mix admin and employee questions. Examples:

- Why did WhatsApp say “monthly (Default)”?
- Member paid but still shows overdue?
- Can employee change plan prices?
- When do automated reminders go out?
- How to undo a wrong payment?
- What happens if WhatsApp is disconnected?

Include **2–3 worked examples** (e.g. member renewing while still active; editing the 2-days-before template).

---

## Formatting rules

- Markdown H1/H2/H3 hierarchy; table of contents in `README.md`
- Tables for permissions, templates, placeholder reference
- Numbered steps for procedures
- Callouts: **Note**, **Admin only**, **Warning**
- Distinguish **automated** vs **manual** WhatsApp sends
- Every dashboard page under `product/src/app/dashboard/**/page.tsx` must appear somewhere or be marked internal/deprecated/repair-only

---

## Quality bar

- Never document unimplemented features as GA (check FEATURE_PARITY)
- Never document playground (`cloud` demo) as production workflow
- Do not embed Part 7 technical appendix — link to `www.gymkhana.fit/developers#deployment` instead
- Maintainer file paths belong only in `cloud/docs/internal/SOURCES_APPENDIX.md`

---

## Slash command

See [commands/doc-product.md](../commands/doc-product.md) for `/doc-product` workflow.
