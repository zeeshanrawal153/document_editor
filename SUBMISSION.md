# Submission

## What's included

A complete, deployable collaborative document editor. All required features are
implemented and working.

### Required features

| Requirement | Status | Where |
|-------------|--------|-------|
| Document CRUD | ✅ | `app/page.js`, `app/api/documents/*` |
| Rich-text editing (bold, italic, underline, headings, lists) | ✅ | `components/Editor.js` |
| Built with TipTap (no hand-rolled contentEditable) | ✅ | `components/Editor.js` |
| File upload (`.txt` / `.md` → editable doc) | ✅ | `app/api/documents/upload`, `lib/convert.js` |
| Upload restricted to `.txt`/`.md` + stated in UI & README | ✅ | dashboard + README |
| Sharing (owner, grant access, My vs Shared) | ✅ | `components/ShareDialog.js`, `app/api/documents/[id]/shares` |
| Mocked auth, ≥3 seeded users, user switcher | ✅ | `components/UserProvider.js`, `scripts/seed.mjs` |
| Persistence (survives refresh, formatting preserved) | ✅ | Turso / libSQL |
| Input validation + error handling | ✅ | every API route |
| ≥1 meaningful automated test | ✅ | `tests/access.test.js` (20 tests total) |

### Tech stack (as specified)

- Next.js (App Router, JavaScript), Tailwind CSS
- TipTap editor
- Turso / libSQL via `@libsql/client` (local SQLite fallback for dev)
- Deploys to Vercel

### Deliverables

| File | Purpose |
|------|---------|
| `README.md` | Setup, run instructions, supported file types, seeded users |
| `ARCHITECTURE.md` | What was prioritized and why; tradeoffs |
| `AI-WORKFLOW.md` | AI workflow note (with placeholders for your observations) |
| `DEPLOYMENT.md` | Step-by-step GitHub + Turso + Vercel deployment |
| `SUBMISSION.md` | This file |
| `scripts/seed.mjs` | Seeds 3 users + one example document |

## How to run locally

```powershell
npm install
npm run seed
npm run dev
# open http://localhost:3000
```

Run the tests:

```powershell
npm test
```

## Seeded users

- **Alice Johnson** (alice@example.com) — owns the example doc
- **Bob Smith** (bob@example.com) — has it shared with them
- **Carol Davis** (carol@example.com) — starts empty

Switch users with the dropdown in the top-right.

## Live deployment

- **URL:** _[YOUR INPUT — paste your Vercel URL here after deploying]_
- **Repo:** _[YOUR INPUT — paste your GitHub repo URL here]_

## Deliberate scope cuts

These were intentional to fit the time budget and keep the app complete and
deployable (details in `ARCHITECTURE.md`):

- No real authentication — mocked user switcher instead.
- `.docx` upload not supported — `.txt`/`.md` only.
- No real-time collaboration, comments, or version history.
- Sharing is binary (view+edit); no separate read-only role.
- Uploaded HTML is not sanitized (single-tenant demo).
