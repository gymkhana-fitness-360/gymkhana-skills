---
name: doc-product
version: "1.1.0"
description: >-
  Generate public operator documentation for Fitness360 — gym owners, managers, and front-desk staff.
  Slash commands: /doc-product (content), /update-docs (full site sync). Output: gymkhana-cloud docs/product/.
compatibility: "Fitness360 product repo (../product or vendor/product); gymkhana-cloud for publishing"
argument-hint: "[generate|outline|section <name>]"
allowed-tools: "shell read write strreplace glob grep"
---

# Fitness360 operator documentation skill

Generate **public-facing product documentation** for gym owners, managers, and front-desk staff who use the Fitness360 dashboard daily.

**Out of scope:** Inngest internals, env var lists, file paths in operator copy, contributor ADRs, API reference, internal runbooks, GymFlo legacy naming, OpenWA, WIP MCP/integrator APIs.

**Companion skills / prompts:**
- **Full site sync:** [commands/update-docs.md](../commands/update-docs.md) — markdown + `product-guides.ts` + PR + deploy
- **Internal maintainer:** [doc-internal/SKILL.md](../doc-internal/SKILL.md)
- Developer / self-host: `gymkhana-cloud/docs/DOCUMENTATION_PROMPT_DEVELOPER.md`

---

## Persona-first structure (mandatory)

Every guide must have clear **entry** and **exit** points for a named persona.

### Personas

| ID | Who | Primary guides |
|----|-----|----------------|
| `all_staff` | Anyone new | Getting started, Glossary, FAQ |
| `front_desk` | Employee / SUB_ADMIN | Daily operations, Renewals (send reminders) |
| `gym_admin` | Owner / ADMIN | Configuration, WhatsApp templates, Campaigns setup |

### Learning paths (hub)

Defined in `cloud/src/data/docs/product-guides.ts` → `PERSONA_PATHS`:

1. **First day** — getting-started → daily-operations → glossary  
2. **Front desk** — getting-started → daily-operations → renewals-retention → faq  
3. **Gym admin** — getting-started → configuration → renewals-retention → daily-operations → faq  

### Per-guide header block

Place immediately after the H1:

```markdown
> **Persona:** …  
> **Entry:** [link or context]  
> **Exit:** [next guide when done]
```

The website also renders `ProductGuideHeader` + `ProductGuideNav` from the manifest — **keep markdown blocks and `product-guides.ts` aligned**.

---

## Before writing

1. **Read code from the product repo only** — `../product` or `vendor/product`. Never infer from cloud playground.
2. Run research checklist in `cloud/docs/internal/DOCUMENTATION_PROMPT_INTERNAL.md`.
3. **Do not invent features.** Use **Admin only** / **Note** for WIP or OSS gaps.
4. Cross-check `product/docs/FEATURE_PARITY.md`.

---

## Branding (mandatory)

| Use | Do not use |
|-----|------------|
| **Fitness360** (or white-label via `NEXT_PUBLIC_APP_NAME`) | GymFlo |
| **Gymkhana** only for `www.gymkhana.fit/docs` links | Gymkhana in simulated in-app labels |
| ₹, IST, WhatsApp-first | Inngest, Prisma, file paths |

Tone: clear, operational, plain English.

---

## Output location

**Markdown:** `gymkhana-cloud/docs/product/`

**Website (update via `/update-docs`):**

- `cloud/src/data/docs/product-guides.ts` — manifest, personas, prev/next
- `cloud/src/components/docs/ProductGuideNav.tsx`
- `cloud/src/components/developers/sections/ProductDocsSection.tsx`
- `cloud/public/docs/screenshots/*.png` — paired with `[[SCREENSHOT: caption]]`

Use `[[SCREENSHOT: description]]` for UI steps. Slug → `public/docs/screenshots/<slug>.png`.

Target: **8,000–15,000 words** total across guides.

---

## Document structure

### Part 1 — Getting started (`01-getting-started.md`)
Entry for all personas. Login, session, navigation, permission matrix, assume-employee view.

### Part 2 — Daily operations (`02-daily-operations.md`)
Front-desk focus: Members, leads, payments, attendance, bills, tasks.

### Part 3 — Renewals & retention (`03-renewals-retention.md`)
Renewals, overdue, reminders, campaigns (segments), WA history.

### Part 4 — Configuration (`04-configuration.md`)
Admin only: team, session, notifications, plans, logs.

### Part 5 — Glossary (`05-glossary.md`)
Reference — link from any guide.

### Part 6 — FAQ (`06-faq.md`)
Exit point for all paths; 20+ Q&A.

### WhatsApp templates (`whatsapp-lifecycle-templates.md`)
Admin exit from configuration path.

---

## Formatting rules

- H1/H2/H3 hierarchy; Purpose → Who → Steps → Tips → Mistakes per workflow
- Tables for permissions and template placeholders
- **Note**, **Admin only**, **Warning** callouts
- Distinguish **automated** vs **manual** WhatsApp
- Link exits with `/docs/guides/<slug>` paths

---

## Quality bar

- Never document unimplemented features as GA
- Never document playground as production
- Maintainer paths → `cloud/docs/internal/SOURCES_APPENDIX.md` only
- After substantive edits, run **`/update-docs`** to sync site + open PR

---

## Slash commands

| Command | Action |
|---------|--------|
| `/doc-product` | Generate or refresh operator markdown only |
| `/update-docs` | Markdown + manifest + hub + screenshots + PR + deploy checklist |

See [commands/doc-product.md](../commands/doc-product.md) and [commands/update-docs.md](../commands/update-docs.md).
