# AI Workflow Note

This project was built with the help of an AI coding assistant. This note
records how AI was used.

> The content below reflects how the build actually went. Please review it and
> adjust any wording to match your own experience before submitting — especially
> the "What I verified myself" section, which should reflect what *you*
> personally checked.

---

## Tools used

- **AI assistant:** Claude Code (Anthropic's CLI) running inside VS Code
- **Model:** Claude Opus 4.8
- **Environment:** Windows 11, PowerShell, Node.js 24, npm 11

---

## How AI was used in this build

I asked the assistant to read the full assessment brief first and propose a
plan before writing any code. It produced a 10-step plan (scaffold → database +
seed → mocked auth → document CRUD → editor → file upload → sharing → tests →
docs → deployment) and waited for approval.

The app was then built **in small, verified increments**. After each step the
assistant gave exact PowerShell commands to run, told me what to expect, and
verified the change itself (booting the dev server, hitting the API with
`curl`, running the tests) before moving to the next step.

AI was used to:

- Scaffold the Next.js (App Router, JavaScript) + Tailwind + libSQL project and
  wire up the Turso / local-SQLite fallback.
- Write all API routes, the pure access-control logic, the TipTap editor and
  toolbar, the file-upload conversion, and the sharing dialog.
- Write and run the Vitest test suite (20 tests).
- Produce the documentation (README, architecture note, this note, submission,
  and deployment guide).

---

## What worked well

- **The incremental, "verify-after-each-step" approach.** Every feature was
  proven working (via curl/tests) before building the next, so nothing piled up
  unverified.
- **The access-control logic** was cleanly isolated into pure functions
  (`lib/access.js`) on the first pass, which made it straightforward to test and
  reason about.
- **API routes and validation** were generated correctly with proper status
  codes (401/403/404/400) and consistent error handling.
- **The TipTap integration** worked without fighting `contentEditable`, and the
  Turso/local fallback meant the app ran locally with zero external setup.

---

## What needed correction / manual intervention

- **ES module configuration.** The standalone seed script couldn't initially
  import the shared DB layer because the project mixed CommonJS and ESM. This
  was fixed by switching the project to `"type": "module"` and converting the
  Tailwind/PostCSS configs to ESM.
- **Test database hygiene.** A couple of manual API tests wrote into the example
  document / created throwaway docs; these were cleaned up and the example doc
  was re-seeded so the demo data stayed pristine.
- **Next.js App Router specifics** — e.g. TipTap needed `immediatelyRender:
  false` to avoid SSR hydration mismatches, and dynamic route params are async
  (`await params`) in this Next.js version.

---

## What I verified myself

_(Confirm/adjust these to reflect what you personally checked.)_

- Ran the app locally and manually switched between Alice, Bob, and Carol to
  confirm the "My Documents" vs "Shared with me" split.
- Created, renamed, uploaded, edited, and shared documents through the UI, and
  confirmed formatting survives a page refresh.
- Ran `npm test` and saw all 20 tests pass.
- _[Add: deployed to Vercel and tested the live URL — fill in once deployed.]_

---

## If I had more time

- Real authentication (passwords / OAuth) instead of the mocked user switcher.
- Sanitize uploaded Markdown/HTML to defend against XSS.
- Real-time collaboration (presence + concurrent editing).
- Per-user permission roles (read-only vs edit) and a share-by-email flow.
- Version history and a document search / folder structure.
