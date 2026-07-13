---
name: doc-product
description: Generate public operator docs for Fitness360 → Mintlify MDX in cloud/product-docs/
always: false
---

# Operator documentation (`/doc-product`)

**Usage:** `/doc-product` · `/doc-product outline` · `/doc-product section renewals`

## Prerequisites

1. Open [doc-product/SKILL.md](../doc-product/SKILL.md) — mandatory
2. Product code at `../product` (workspace) or `vendor/product` (from cloud clone)
3. Write targets in **`gymkhana-cloud`** repo: `product-docs/*.mdx` and `docs.json`

```bash
node -p "require('../product/package.json').name"   # → fitness360
```

## Workflow

### `/doc-product outline`

1. List every `product/src/app/dashboard/**/page.tsx` with one-line purpose
2. Draft planned pages in `cloud/product-docs/index.mdx` Card grid
3. Flag WIP/deprecated/admin-only pages — do not write prose yet

### `/doc-product` (full generate)

1. Complete research checklist (`cloud/docs/internal/DOCUMENTATION_PROMPT_INTERNAL.md`)
2. Write or update MDX in `cloud/product-docs/` (or legacy `.md` + migrate script)
3. Sync `cloud/docs.json` navigation and redirects
4. Update `SOURCES_APPENDIX.md` (internal) with file paths per section
5. Run `node scripts/migrate-product-docs-to-mdx.mjs` if editing legacy `.md`

### `/doc-product section <name>`

Regenerate a single guide (e.g. `renewals` → `renewals-retention.mdx`).

## Mintlify component cheat sheet

```mdx
---
title: "Guide title"
description: "One-line summary for search and SEO"
---

<Info>
  **Persona:** …  
  **Entry:** [link](/docs)  
  **Exit:** [next guide](/docs/slug)
</Info>

<Note>Operational tip.</Note>
<Warning>Something can go wrong.</Warning>
<Check>**Admin only.** Restricted action.</Check>

<Frame caption="UI step">
  ![caption](/images/docs/screenshots/slug.png)
</Frame>
```

## Completion gates

- [ ] No GymFlo / GKC / OpenWA in operator copy
- [ ] ADMIN vs Employee matrix matches `app-sidebar.tsx` + `rbac/account-roles.ts`
- [ ] WhatsApp: automated vs manual + OSS gaps stated
- [ ] FEATURE_PARITY cross-checked for documented features
- [ ] `docs.json` navigation includes new pages
- [ ] Redirects added for any renamed slugs
- [ ] Links use `/docs/<slug>` (not `/docs/guides/<slug>`)

## Install this skill

```bash
npx skills add gymkhana-fitness-360/gymkhana-skills@doc-product -y
npx skills add ../gymkhana-skills -s doc-product -y
```
