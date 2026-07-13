---
name: doc-product
description: Generate public operator docs for Fitness360 → cloud/docs/product/
always: false
---

# Operator documentation (`/doc-product`)

**Usage:** `/doc-product` · `/doc-product outline` · `/doc-product section renewals`

## Prerequisites

1. Open [doc-product/SKILL.md](../doc-product/SKILL.md) — mandatory
2. Product code at `../product` (workspace) or `vendor/product` (from cloud clone)
3. Write targets in **`gymkhana-cloud`** repo: `docs/product/*.md`

```bash
# Verify product checkout
node -p "require('../product/package.json').name"   # → fitness360
```

## Workflow

### `/doc-product outline`

1. List every `product/src/app/dashboard/**/page.tsx` with one-line purpose
2. Draft `cloud/docs/product/README.md` TOC with links to planned files
3. Flag WIP/deprecated/admin-only pages — do not write prose yet

### `/doc-product` (full generate)

1. Complete research checklist (`cloud/docs/internal/DOCUMENTATION_PROMPT_INTERNAL.md`)
2. Write or update `01-getting-started.md` through `06-faq.md`
3. Extend `whatsapp-lifecycle-templates.md` only where the code diverges from existing guide
4. Update `SOURCES_APPENDIX.md` (internal) with file paths per section
5. Remind human to wire `DocsLayout.tsx` and open PR on `docs/*` branch

### `/doc-product section <name>`

Regenerate a single file (e.g. `renewals` → `03-renewals-retention.md`).

## Completion gates

- [ ] No GymFlo / GKC / OpenWA in operator copy
- [ ] ADMIN vs Employee matrix matches `app-sidebar.tsx` + `rbac/account-roles.ts`
- [ ] WhatsApp: automated vs manual + OSS gaps stated
- [ ] FEATURE_PARITY cross-checked for documented features
- [ ] Human notified to register new `/docs/*` routes in cloud

## Install this skill

```bash
npx skills add gymkhana-fitness-360/gymkhana-skills@doc-product -y
# or local:
npx skills add ../gymkhana-skills -s doc-product -y
```
