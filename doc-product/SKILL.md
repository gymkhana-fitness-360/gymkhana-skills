---
name: doc-product
version: "2.0.0"
description: >-
  Generate public operator documentation for Fitness360 — gym owners, managers, and front-desk staff.
  Slash commands: /doc-product (content), /update-docs (full site sync). Output: Mintlify MDX in cloud/product-docs/.
compatibility: "Fitness360 product repo (../product or vendor/product); gymkhana-cloud for publishing"
argument-hint: "[generate|outline|section <name>]"
allowed-tools: "shell read write strreplace glob grep"
---

# Fitness360 operator documentation skill

Generate **public-facing product documentation** for gym owners, managers, and front-desk staff who use the Fitness360 dashboard daily.

**Published via Mintlify** at `www.gymkhana.fit/docs` (proxied through cloud Vercel rewrites).

**Out of scope:** Inngest internals, env var lists, file paths in operator copy, contributor ADRs, API reference, internal runbooks, GymFlo legacy naming, OpenWA, WIP MCP/integrator APIs.

**Companion skills / prompts:**
- **Full site sync:** [commands/update-docs.md](../commands/update-docs.md) — MDX + `docs.json` + PR + deploy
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

Defined in `cloud/product-docs/index.mdx` as Mintlify **Card** / **CardGroup** components:

1. **First day** — getting-started → daily-operations → glossary  
2. **Front desk** — getting-started → daily-operations → renewals-retention → faq  
3. **Gym admin** — getting-started → configuration → renewals-retention → daily-operations → faq  

### Per-guide persona block

Place immediately after frontmatter as Mintlify `<Info>`:

```mdx
<Info>
  **Persona:** All staff — start here  
  **Entry:** [Product guides](/docs)  
  **Exit:** Continue to [Daily operations](/docs/daily-operations)
</Info>
```

When editing legacy `.md` sources in `cloud/docs/product/`, run `node scripts/migrate-product-docs-to-mdx.mjs` to regenerate MDX.

---

## Before writing

1. **Read code from the product repo only** — `../product` or `vendor/product`. Never infer from cloud playground.
2. Run research checklist in `cloud/docs/internal/DOCUMENTATION_PROMPT_INTERNAL.md`.
3. **Do not invent features.** Use `<Note>`, `<Warning>`, `<Check>` for WIP or OSS gaps.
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

**Primary (Mintlify MDX):** `cloud/product-docs/*.mdx`

**Legacy source (optional):** `cloud/docs/product/*.md` — edit then migrate via script

**Site config (update via `/update-docs`):**

- `cloud/docs.json` — navigation groups, redirects, branding
- `cloud/product-docs/index.mdx` — hub with persona Cards
- `cloud/product-docs/whats-new.mdx` — release changelog
- `cloud/images/docs/screenshots/*.png` — paired with `<Frame>` components

### Mintlify component cheat sheet

| Intent | Syntax |
|--------|--------|
| Note | `<Note>…</Note>` |
| Warning | `<Warning>…</Warning>` |
| Admin only | `<Check>**Admin only.** …</Check>` |
| Screenshot | `<Frame caption="…">![alt](/images/docs/screenshots/slug.png)</Frame>` |
| Hub card | `<Card title="…" icon="users" href="/docs/slug">…</Card>` |
| Card grid | `<CardGroup cols={2}>…</CardGroup>` |

Internal links use flat paths: `/docs/<slug>` (not `/docs/guides/<slug>`).

Target: **8,000–15,000 words** total across guides.

---

## Document structure

| MDX file | Slug | Focus |
|----------|------|-------|
| `getting-started.mdx` | getting-started | Login, session, navigation, permissions |
| `daily-operations.mdx` | daily-operations | Members, leads, payments, attendance, bills |
| `renewals-retention.mdx` | renewals-retention | Renewals, overdue, reminders, campaigns |
| `configuration.mdx` | configuration | Admin: team, session, notifications, plans |
| `glossary.mdx` | glossary | Plain-language definitions |
| `faq.mdx` | faq | 20+ Q&A — exit for all paths |
| `whatsapp-lifecycle-templates.mdx` | whatsapp-lifecycle-templates | Admin exit from configuration |
| `index.mdx` | (home) | Persona paths + topic cards |
| `whats-new.mdx` | whats-new | Release changelog |

---

## Formatting rules

- YAML frontmatter: `title`, `description` on every page
- H2/H3 hierarchy; Purpose → Who → Steps → Tips → Mistakes per workflow
- Tables for permissions and template placeholders
- Mintlify callouts (`<Note>`, `<Warning>`, `<Check>`) — not bold inline
- Distinguish **automated** vs **manual** WhatsApp
- Link exits with `/docs/<slug>` paths

---

## Quality bar

- Never document unimplemented features as GA
- Never document playground as production
- Maintainer paths → `cloud/docs/internal/SOURCES_APPENDIX.md` only
- After substantive edits, run **`/update-docs`** to sync `docs.json` + MDX + open PR

---

## Slash commands

| Command | Action |
|---------|--------|
| `/doc-product` | Generate or refresh operator MDX |
| `/update-docs` | MDX + docs.json + changelog + screenshots + PR |

See [commands/doc-product.md](../commands/doc-product.md) and [commands/update-docs.md](../commands/update-docs.md).
