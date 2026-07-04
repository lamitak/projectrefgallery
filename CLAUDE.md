# Lamitak Project Reference Gallery

Internal tool for browsing project photos tagged with product SKUs. Staff search
by SKU code, product name, category, or country to find reference photos from
completed projects.

> **Context:** This project was built iteratively in Claude chat conversations
> and is now maintained in Claude Code. The codebase in this repo is the single
> source of truth — don't assume any chat-era version of a file is current.

## Stack

- **Frontend:** [index.html](index.html) — the entire app in one file. React 18
  via unpkg CDN + Babel standalone (in-browser JSX transpilation). SheetJS (xlsx)
  for Excel import, JSZip for carousel ZIP export. **There is no build step, no
  node_modules, no package.json.**
- **API:** [functions/api/[[path]].js](functions/api/[[path]].js) — a single
  Cloudflare Pages Function handling all `/api/*` routes.
- **Database:** Cloudflare D1 (SQLite), binding `DB`, database name `gallery-db`.
  Schema in [schema.sql](schema.sql).
- **Images:** Cloudflare R2, binding `IMAGES`, bucket `gallery-images`. Stored
  under `{projectId}/{basename}.{ext}` with `thumb_`-prefixed thumbnails; served
  back through `GET /api/images/{key}`.
- **Auth:** Cloudflare Zero Trust (Access) with email OTP in front of the whole
  site. The authenticated user's email arrives in the
  `Cf-Access-Authenticated-User-Email` header. Admin area has an additional
  username/password login checked against the `settings` table
  (`POST /api/auth/login`).
- **Bindings:** [wrangler.toml](wrangler.toml).

## Architecture

### Frontend (index.html)

One `<script type="text/babel">` block. Major components, in file order:

- `SKUPicker`, `Lightbox` — shared widgets
- `PublicPage` — browse/search UI: projects view and flattened images view,
  filters by category and country, project detail with per-image SKU tags
- `AdminSKUs`, `AdminProjects`, `AdminCategories` — CRUD screens
- `ExcelImporter` — SheetJS bulk import (upload → column mapping → preview → done)
- `LoginModal` — admin password gate
- `MarketingStudio` / `StudioEditor` — canvas-based image annotation tool with
  drafts persisted via `/api/marketing/drafts`
- `AdminActivity` — activity log viewer (`GET /api/log`)
- `AdminSettings` — logo, admin credentials, JSON export/import/reset
- `App` — root shell; loads all data with one `GET /api/data` call on mount

The `INIT_CATEGORIES` / `INIT_SKUS` / `INIT_PROJECTS` constants near the top are
demo/fallback data only — real data always comes from the API.

### API (functions/api/[[path]].js)

A single `onRequest` export with an if/else route table on `path` + `method`.
Key routes:

- `GET /api/data` — returns everything in one payload (categories, SKUs,
  projects assembled with their SKU tags and images, settings). The frontend
  re-fetches this after most mutations.
- SKU / project / category CRUD, including `POST /api/skus/bulk` for Excel import
- `POST /api/projects/:id/images` — multipart upload (file + optional
  client-generated thumbnail) to R2
- `PUT /api/projects/:id/images/:imgId` — caption and per-image SKU tags
- `POST /api/log` — client-side event logging, whitelisted to
  `view_project`, `download_image`, `download_project_all`, `search`
- `GET /api/log` — filterable activity log for the admin tab
- `/api/marketing/drafts` — CRUD for Marketing Studio drafts

Every mutating route calls `logActivity()` (writes to `activity_log`,
silently swallows errors). API errors return `{ error }` JSON via `err()`.

### Database

Tables: `categories`, `skus`, `projects`, `project_sku_tags` (project↔SKU),
`project_images`, `image_sku_tags` (image↔SKU), `settings` (key/value),
`activity_log`, `marketing_drafts`. Junction tables use composite primary keys
with `ON DELETE CASCADE`, but the API also deletes tag rows explicitly —
keep doing both when adding delete paths.

## Deployment

Push to `main` → Cloudflare Pages auto-deploys. That's the whole pipeline —
there is no CI, no tests, no build. **A pushed syntax error goes straight to
production**, so sanity-check JSX/JS carefully before committing.

## Migrations

D1 schema changes are applied manually against the remote database:

```sh
wrangler d1 execute gallery-db --remote --command "ALTER TABLE ..."
```

Also update [schema.sql](schema.sql) to match — it is the canonical schema for
fresh setups (statements use `IF NOT EXISTS` / `INSERT OR IGNORE` so it's safe
to re-run). Note `schema.sql` is not automatically applied anywhere; the remote
command is what changes production.

## Coding conventions

- **Everything inline.** Styles are inline `style={{ }}` objects using CSS
  variables (`var(--text)`, `var(--accent)`, etc.) for theming. Shared style
  objects (`btnBase`, `inputBase`, `pill`) and font constants (`mono`, `sans`)
  live near the top of the script. Icons come from the local `I` component
  (`<I n="search" size={16} />`) — add new paths to its `d` map, don't import
  an icon library.
- **Stay ES5-safe-ish but JSX-heavy.** Babel standalone transpiles with
  `env,react` presets; modern syntax is fine, but there are no imports/modules —
  everything is one script scope.
- **API style:** routes are matched with `path.startsWith` / `path.match`
  regexes inside the big if-chain — follow the existing order (more specific
  routes like `/featured` and `/images` are excluded from generic project
  routes by `!path.includes(...)` guards). D1 access via
  `db.prepare(...).bind(...).run()/.first()/.all()` with `?` placeholders only.
- **Naming:** DB columns are `snake_case`, JSON payloads are `camelCase`;
  the API does the mapping (e.g. `internal_only` → `internalOnly`).
- **Activity logging:** any new mutating route should call `logActivity()`;
  any new client-side loggable action must be added to the `allowed` list in
  `POST /api/log`.
- **Internal-only projects** (`internalOnly`) are still returned to all
  authenticated users — the flag drives "do not distribute" badges in the UI,
  not access control.
