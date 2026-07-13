---
name: doc-internal
version: "1.0.0"
description: >-
  Internal maintainer documentation workflow — research product/, update SOURCES_APPENDIX,
  sync FEATURE_PARITY, and orchestrate /update-docs across cloud + product repos.
compatibility: "gymkhana-cloud (private), product (OSS), gymkhana-skills"
argument-hint: "[audit|sync-parity|appendix]"
allowed-tools: "shell read write strreplace glob grep"
---

# Gymkhana documentation — internal maintainer skill

**Gymkhana team only.** Never publish output from this skill to public operator pages.

Use for:
- Auditing doc accuracy against `product/` code
- Maintaining `cloud/docs/internal/SOURCES_APPENDIX.md`
- Syncing `product/docs/FEATURE_PARITY.md` with shipped features
- Orchestrating the full **`/update-docs`** workflow (see [commands/update-docs.md](../commands/update-docs.md))

---

## Audience separation (non-negotiable)

| Skill / prompt | Audience | Repos | Public URL |
|----------------|----------|-------|------------|
| `doc-product` | Gym staff | `cloud/docs/product/` | `www.gymkhana.fit/docs` |
| `DOCUMENTATION_PROMPT_DEVELOPER.md` | Self-hosters / integrators | `cloud/docs/` | `/developers` |
| **doc-internal** (this) | Maintainers | `cloud/docs/internal/` | Never |
| CONTRIBUTING + ADRs | OSS contributors | `product/docs/` | GitHub |

---

## Canonical references

- Research checklist: `cloud/docs/internal/DOCUMENTATION_PROMPT_INTERNAL.md`
- File path appendix: `cloud/docs/internal/SOURCES_APPENDIX.md`
- Site manifest (personas, prev/next): `cloud/src/data/docs/product-guides.ts`
- Deploy: merge to `gymkhana-cloud` `main` → `deploy-production.yml` → Vercel

---

## `/update-docs` (primary workflow)

When the user runs **`/update-docs`**, follow [commands/update-docs.md](../commands/update-docs.md) end-to-end:

1. Research `product/` (dashboard routes, domains, FEATURE_PARITY)
2. Regenerate operator markdown via `doc-product` rules
3. Update website wiring (`product-guides.ts`, `ProductDocsSection`, guide routes)
4. Update internal appendix + parity rows if features changed
5. Branch `docs/update-docs-YYYYMMDD` in **cloud**, open PR
6. Optional: PR in **product** for FEATURE_PARITY only

**Do not** commit secrets, `.env`, or internal-only paths into operator copy.

---

## Sub-commands

### `audit`

Compare `cloud/docs/product/*.md` against current `product/src/app/dashboard/**` and `app-sidebar.tsx`. Report:
- Missing dashboard pages
- Stale GymFlo / OpenWA references
- Admin-only features documented as employee-accessible
- Screenshots referenced but missing in `cloud/public/docs/screenshots/`

### `sync-parity`

After doc generation, add rows to `product/docs/FEATURE_PARITY.md` for newly documented GA features.

### `appendix`

Refresh `SOURCES_APPENDIX.md` with file paths touched during the update-docs pass (maintainer eyes only).

---

## Slash commands

| Command | Skill |
|---------|-------|
| `/doc-product` | Operator content generation |
| `/update-docs` | Full sync: markdown + site + PR (uses both skills) |
| `/doc-internal audit` | Accuracy audit only |
