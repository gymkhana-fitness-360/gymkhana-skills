# `/update-docs` — sync operator docs to the public site

End-to-end workflow: research product code → update markdown → wire website → open PR → deploy on merge.

**Skills used:** `doc-product` (content) + `doc-internal` (routing, parity, appendix)

---

## When to run

- New dashboard features shipped in `product/`
- Operator guides are stale vs production UI
- Persona paths or guide navigation need updating
- Screenshots need adding under `public/docs/screenshots/`

---

## Step 1 — Research (product repo)

From workspace root, read **`product/`** only:

```bash
# Dashboard surface area
find product/src/app/dashboard -name 'page.tsx' | sort

# Nav + admin gating
cat product/src/components/app-sidebar.tsx

# Parity baseline
cat product/docs/FEATURE_PARITY.md
```

Follow the full checklist in `cloud/docs/internal/DOCUMENTATION_PROMPT_INTERNAL.md`.

---

## Step 2 — Update operator markdown (cloud)

Edit **`cloud/docs/product/`**:

| File | Slug |
|------|------|
| `01-getting-started.md` | `getting-started` |
| `02-daily-operations.md` | `daily-operations` |
| `03-renewals-retention.md` | `renewals-retention` |
| `04-configuration.md` | `configuration` |
| `05-glossary.md` | `glossary` |
| `06-faq.md` | `faq` |
| `whatsapp-lifecycle-templates.md` | `whatsapp-lifecycle-templates` |

### Required structure per guide

1. **Entry/exit block** (top of file, after H1):

```markdown
> **Persona:** …  
> **Entry:** …  
> **Exit:** …
```

2. **Persona narration** — write for front desk OR admin; mark **Admin only** sections
3. **`[[SCREENSHOT: caption]]`** — UI steps that benefit from visuals
4. **Internal links** — use `/docs/guides/<slug>` paths (rendered on site)

Apply rules from `gymkhana-skills/doc-product/SKILL.md` (branding, business rules, no GymFlo).

---

## Step 3 — Update website wiring (cloud)

Keep these files in sync with markdown:

| File | Purpose |
|------|---------|
| `src/data/docs/product-guides.ts` | **Canonical manifest** — slugs, personas, prev/next, `DOC_SIDEBAR_SECTIONS` |
| `src/components/docs/DocGuidePage.tsx` | GitBook-style shell: breadcrumbs, TOC, prev/next |
| `src/components/docs/ProductGuideFromFile.tsx` | Loads MD into `DocGuidePage` |
| `src/lib/docs/markdown-structure.ts` | TOC extraction, heading ids, reading time |
| `src/components/docs/index.ts` | Reusable component catalog |
| `src/components/developers/sections/ProductDocsSection.tsx` | Hub — persona paths + guide index |
| `src/components/docs/DocsLayout.tsx` | Left sidebar from `DOC_SIDEBAR_SECTIONS` |
| `src/app/docs/guides/[slug]/page.tsx` | Static routes from manifest |

### Reusable doc components (do not duplicate in pages)

| Component | Role |
|-----------|------|
| `DocGuidePage` | Page wrapper |
| `DocBreadcrumbs` | Docs → chapter trail |
| `DocTableOfContents` | Sticky right nav (h2/h3, scroll spy) |
| `DocMobileTableOfContents` | Collapsible TOC on mobile |
| `DocPrevNext` | Previous / next chapter |
| `DocPersonaBanner` | Persona + min read |
| `ProductMarkdown` | Markdown body (`##` / `###` get anchor ids) |

### Persona learning paths (in `product-guides.ts`)

- **new_user** — getting-started → daily-operations → glossary
- **front_desk** — getting-started → daily-operations → renewals-retention → faq
- **gym_admin** — getting-started → configuration → renewals-retention → daily-operations → faq

When adding a guide, update manifest **and** sidebar **and** hub cards.

---

## Step 4 — Screenshots

1. Grep guides for `[[SCREENSHOT:` placeholders
2. Add PNGs to `cloud/public/docs/screenshots/<slug>.png` (see README there)
3. List any missing screenshots in the PR description

---

## Step 5 — Internal + product sync

| Repo | File | When |
|------|------|------|
| cloud | `docs/internal/SOURCES_APPENDIX.md` | New code paths referenced |
| product | `docs/FEATURE_PARITY.md` | New GA features documented |
| cloud | `src/data/releases/releases.ts` | User-facing release notes (if shipping) |

---

## Step 6 — Branch and PR (cloud)

```bash
cd cloud
git checkout main && git pull
git checkout -b docs/update-docs-$(date +%Y%m%d)
git add docs/product/ src/data/docs/ src/components/docs/ src/components/developers/sections/ProductDocsSection.tsx public/docs/screenshots/
git commit -m "$(cat <<'EOF'
docs: sync operator guides with persona paths and site wiring

EOF
)"
git push -u origin HEAD
gh pr create --title "docs: operator guide sync" --body "$(cat <<'EOF'
## Summary
- Persona-based entry/exit in operator guides
- Sync product-guides manifest with hub and prev/next nav
- Screenshots: [list added or TODO]

## Test plan
- [ ] /docs hub shows three learning paths
- [ ] Each /docs/guides/* page has header + prev/next footer
- [ ] No Developers/Architecture in operator sidebar
- [ ] Production deploy succeeds after merge

EOF
)"
```

Optional **product** PR for FEATURE_PARITY only.

---

## Step 7 — Deploy

Merge cloud PR to `main`. GitHub Actions `deploy-production.yml` publishes to www.gymkhana.fit.

Verify:

```bash
curl -s -o /dev/null -w '%{http_code}' https://www.gymkhana.fit/docs
curl -s -o /dev/null -w '%{http_code}' https://www.gymkhana.fit/docs/guides/getting-started
```

---

## What NOT to publish

- `cloud/docs/internal/*` (except via private repo — never on /docs)
- File paths, env vars, Inngest/Prisma jargon in operator copy
- Playground-only flows as production workflows
- WIP integrator APIs (MCP) in operator sidebar — `/developers` only when GA
