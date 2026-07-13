# `/update-docs` — sync operator docs to Mintlify

End-to-end workflow: research product code → update MDX → sync `docs.json` → open PR → deploy on merge.

**Skills used:** `doc-product` (content) + `doc-internal` (routing, parity, appendix)

---

## When to run

- New dashboard features shipped in `product/`
- Operator guides are stale vs production UI
- Persona paths or guide navigation need updating
- Screenshots need adding under `images/docs/screenshots/`

---

## Step 1 — Research (product repo)

From workspace root, read **`product/`** only:

```bash
find product/src/app/dashboard -name 'page.tsx' | sort
cat product/src/components/app-sidebar.tsx
cat product/docs/FEATURE_PARITY.md
```

Follow the full checklist in `cloud/docs/internal/DOCUMENTATION_PROMPT_INTERNAL.md`.

---

## Step 2 — Update operator content (cloud)

### Option A — Edit MDX directly

Edit **`cloud/product-docs/*.mdx`** with Mintlify components (see `doc-product/SKILL.md` cheat sheet).

### Option B — Edit legacy markdown then migrate

1. Edit **`cloud/docs/product/*.md`**
2. Run migration:

```bash
cd cloud
node scripts/migrate-product-docs-to-mdx.mjs
```

| Legacy file | Mintlify slug |
|-------------|---------------|
| `01-getting-started.md` | `getting-started` |
| `02-daily-operations.md` | `daily-operations` |
| `03-renewals-retention.md` | `renewals-retention` |
| `04-configuration.md` | `configuration` |
| `05-glossary.md` | `glossary` |
| `06-faq.md` | `faq` |
| `whatsapp-lifecycle-templates.md` | `whatsapp-lifecycle-templates` |

### Required structure per guide

1. **Frontmatter:** `title`, `description`
2. **Persona `<Info>` block** at top of body
3. **`<Frame>`** for UI screenshots
4. **Internal links:** `/docs/<slug>` (flat paths)

---

## Step 3 — Sync Mintlify config (cloud)

| File | Purpose |
|------|---------|
| `docs.json` | **Canonical manifest** — navigation groups, redirects, branding, navbar |
| `product-docs/index.mdx` | Hub — persona Cards + topic grid |
| `product-docs/whats-new.mdx` | Changelog from `src/data/releases/releases.ts` |

### Navigation groups (in `docs.json`)

- **Overview** → `product-docs/index`
- **Guides** → getting-started, daily-operations, renewals-retention, configuration
- **Reference** → glossary, faq, whatsapp-lifecycle-templates
- **Product** → whats-new

### Redirects (in `docs.json`)

Keep legacy URL support:

- `/docs/guides/:slug` → `/docs/:slug`
- `/docs/updates` → `/docs/whats-new`

When adding a new guide, update `docs.json` navigation **and** hub Cards in `index.mdx`.

---

## Step 4 — Screenshots

1. Grep MDX for `<Frame` placeholders
2. Add PNGs to `cloud/images/docs/screenshots/<slug>.png`
3. Also keep copies in `cloud/public/docs/screenshots/` if needed for legacy references
4. List any missing screenshots in the PR description

---

## Step 5 — Developers search index

When adding new developer portal sections:

```bash
cd cloud
npm run build:search-index
```

After updating `product/docs/releases.json`:

```bash
cd cloud
npm run sync:releases
```

---

## Step 6 — Internal + product sync

| Repo | File | When |
|------|------|------|
| cloud | `docs/internal/SOURCES_APPENDIX.md` | New code paths referenced |
| product | `docs/FEATURE_PARITY.md` | New GA features documented |
| cloud | `product-docs/whats-new.mdx` | User-facing release notes (run `npm run sync:releases`) |
| product | `docs/releases.json` | Structured manifest — source for portal + GitHub release validation |

---

## Step 7 — Branch and PR (cloud)

```bash
cd cloud
git checkout -b docs/update-docs-$(date +%Y%m%d)
git add docs.json product-docs/ docs/product/ images/docs/screenshots/ docs/MINTLIFY_SETUP.md
git commit -m "$(cat <<'EOF'
docs: sync operator guides to Mintlify MDX

EOF
)"
git push -u origin HEAD
gh pr create --title "docs: operator guide sync (Mintlify)" --body "$(cat <<'EOF'
## Summary
- Persona-based entry/exit in operator MDX
- Sync docs.json navigation and redirects
- Screenshots: [list added or TODO]

## Test plan
- [ ] Mintlify preview deploy green
- [ ] /docs hub shows three learning paths
- [ ] /docs/guides/getting-started redirects to /docs/getting-started
- [ ] /docs/architecture still served by Next.js
- [ ] /developers ⌘K search works

EOF
)"
```

---

## Step 8 — Deploy

1. Merge cloud PR to `main`
2. Verify Mintlify dashboard deploy (see `cloud/docs/MINTLIFY_SETUP.md`)
3. Confirm `vercel.json` subdomain matches Mintlify project

```bash
curl -s -o /dev/null -w '%{http_code}' https://www.gymkhana.fit/docs
curl -s -o /dev/null -w '%{http_code}' https://www.gymkhana.fit/docs/getting-started
```

Local preview:

```bash
cd cloud && npm run docs:dev    # Mintlify product docs
cd cloud && npm run dev         # /developers + /docs/architecture
```

---

## What NOT to publish

- `cloud/docs/internal/*`
- File paths, env vars, Inngest/Prisma jargon in operator copy
- Playground-only flows as production workflows
- WIP integrator APIs in operator sidebar — `/developers` only when GA
