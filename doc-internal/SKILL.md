---
name: doc-internal
version: "1.1.0"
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
| `doc-product` | Gym staff | `cloud/product-docs/*.mdx` | `www.gymkhana.fit/docs` (Mintlify) |
| `DOCUMENTATION_PROMPT_DEVELOPER.md` | Self-hosters / integrators | `cloud/src/components/developers/` | `/developers` |
| **doc-internal** (this) | Maintainers | `cloud/docs/internal/` | Never |
| CONTRIBUTING + ADRs | OSS contributors | `product/docs/` | GitHub + `/docs/architecture` |

---

## Canonical references

- Research checklist: `cloud/docs/internal/DOCUMENTATION_PROMPT_INTERNAL.md`
- File path appendix: `cloud/docs/internal/SOURCES_APPENDIX.md`
- Site manifest: `cloud/docs.json` (navigation, redirects, branding)
- Mintlify setup: `cloud/docs/MINTLIFY_SETUP.md`
- Developers search index: `cloud/src/data/developers/search-index.generated.ts`
- Deploy: merge to `gymkhana-cloud` `main` → `deploy-production.yml` → Vercel

---

## `/update-docs` (primary workflow)

When the user runs **`/update-docs`**, follow [commands/update-docs.md](../commands/update-docs.md) end-to-end:

1. Research `product/` (dashboard routes, domains, FEATURE_PARITY)
2. Regenerate operator MDX via `doc-product` rules
3. Sync `docs.json` navigation + redirects + hub Cards
4. Run `npm run build:search-index` if developer sections changed
5. Update internal appendix + parity rows if features changed
6. Branch `docs/update-docs-YYYYMMDD` in **cloud**, open PR
7. Optional: PR in **product** for FEATURE_PARITY only

**Do not** commit secrets, `.env`, or internal-only paths into operator copy.

---

## Sub-commands

### `audit`

Compare `cloud/product-docs/*.mdx` (and legacy `docs/product/*.md`) against `product/src/app/dashboard/**` and `app-sidebar.tsx`. Report:
- Missing dashboard pages
- Stale GymFlo / OpenWA references
- Admin-only features documented as employee-accessible
- Screenshots referenced but missing in `cloud/images/docs/screenshots/`
- `docs.json` navigation missing new pages
- Redirect coverage for renamed slugs (`/docs/guides/*` → `/docs/*`)

### `sync-parity`

After doc generation, add rows to `product/docs/FEATURE_PARITY.md` for newly documented GA features.

### `appendix`

Refresh `SOURCES_APPENDIX.md` with file paths touched during the update-docs pass (maintainer eyes only).

---

## Slash commands

| Command | Skill |
|---------|-------|
| `/doc-product` | Operator MDX content generation |
| `/update-docs` | Full sync: MDX + docs.json + PR (uses both skills) |
| `/doc-internal audit` | Accuracy audit only |
