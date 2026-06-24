# Architecture Notes

A short note on what I prioritized, the key decisions, and the tradeoffs I made
within the time budget.

## Priorities

The brief explicitly rewards a **complete, deployed, working** app over a fancy
incomplete one, with clearly documented scope cuts. So I optimized for:

1. **Every required feature working end-to-end** — CRUD, rich text, upload,
   sharing, persistence, validation, and a meaningful test.
2. **Deployability at every step** — no code that breaks on Vercel's serverless
   runtime (no runtime filesystem writes in production).
3. **A clean, testable access-control core** — since sharing correctness is the
   most interesting logic, I isolated it into pure functions and tested it.

## Stack

- **Next.js (App Router, JavaScript)** — one framework for both UI and API
  routes, deploys to Vercel with zero config.
- **Tailwind CSS** — fast, consistent styling without separate CSS files.
- **TipTap** — robust rich-text editor (per the brief; no hand-rolled
  `contentEditable`).
- **Turso / libSQL via `@libsql/client`** — SQLite semantics that work both
  locally (a file) and on serverless (hosted Turso) through the same client.

## Key decisions & tradeoffs

Each line is a deliberate scope/design choice.

- **Content stored as HTML, not TipTap JSON.** Simplest path that preserves
  formatting and renders directly. Tradeoff: less structured than JSON, but
  fully sufficient here.
- **Mocked auth via an `x-user-id` header + localStorage.** No passwords or
  sessions. Tradeoff: zero security — intentional per the brief.
- **Access control as pure functions (`lib/access.js`).** Decoupled from the DB
  so it's trivially unit-testable; this is where the required automated test
  lives.
- **Capability model:** owner + shared users can **view/edit**; only the owner
  can **delete** or **manage sharing**. Clear and testable.
- **Autosave (debounced) + manual Save.** Feels like Google Docs and avoids lost
  work. Tradeoff: more requests than save-on-button-only.
- **Schema auto-created with `CREATE TABLE IF NOT EXISTS`; no migration tool.**
  One less moving part for a timeboxed project.
- **Local SQLite fallback for dev.** Run the app with zero external setup; Turso
  env vars are only needed for production (enforced — production throws if the
  URL is missing).
- **`.docx` upload intentionally skipped.** Parsing Word documents reliably is
  expensive for the timebox; restricting to `.txt`/`.md` is documented in the
  UI and README.
- **`window.prompt`/`confirm` for create/rename/delete** instead of custom
  modals — saves UI time while staying fully functional. (Sharing got a proper
  modal because it's the richer interaction.)

## Things intentionally NOT built

Per the brief's "keep it scoped" instruction:

- Real authentication (passwords, sessions, OAuth)
- Real-time collaboration / presence
- Comments, version history, document folders
- Per-user read-only vs edit roles (sharing is binary)
- Markdown/HTML sanitization (single-tenant demo)

## Data model

```
users(id, name, email)
documents(id, title, content, owner_id, created_at, updated_at)
shares(document_id, user_id)            -- composite PK
```

Access for a user = **owns the document** OR **a `shares` row exists** for them.

## Request flow (example: opening a shared doc)

1. Client sends `GET /api/documents/:id` with `x-user-id` header.
2. `getCurrentUser()` resolves the header to a user row.
3. `getDocumentRecord()` loads the doc + its share list.
4. `canView()` (pure) decides access → 200, 403, or 404.
5. Client renders the TipTap editor; edits autosave via `PATCH`.
