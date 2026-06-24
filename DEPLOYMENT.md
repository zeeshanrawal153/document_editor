# Deployment Guide

Step-by-step instructions to put this app online for free:
**GitHub → Turso (database) → Vercel (hosting)**.

Everything here is free. Do the steps in order. Exact commands are for
**Windows PowerShell**.

---

## Part 1 — Push to GitHub

### 1.1 Make sure secrets aren't committed

The repo already has a `.gitignore` that excludes `.env`, `.env.local`, and the
local database. Double-check you have **no** `.env.local` with real tokens about
to be committed (it's fine if it exists locally — git ignores it).

### 1.2 Initialize git and commit

```powershell
cd c:\Users\ARRae\Downloads\assesment
git init
git add .
git commit -m "Collab Docs assessment"
```

### 1.3 Create the GitHub repo and push

**Option A — using the GitHub CLI (if you have `gh` installed):**

```powershell
gh repo create collab-docs --private --source=. --remote=origin --push
```

**Option B — manually:**
1. Go to <https://github.com/new>, create a repo named `collab-docs`
   (private is fine). **Don't** add a README/gitignore (you already have them).
2. Then run (replace `YOUR-USERNAME`):

```powershell
git remote add origin https://github.com/YOUR-USERNAME/collab-docs.git
git branch -M main
git push -u origin main
```

✅ Your code is now on GitHub.

---

## Part 2 — Create the Turso database (free)

Turso gives you a hosted libSQL/SQLite database on its free tier.

### 2.1 Sign up

1. Go to <https://turso.tech> and sign up (you can use your GitHub account).
2. Open the dashboard at <https://app.turso.tech>.

### 2.2 Create a database

1. In the dashboard, click **Create Database** (or **Databases → Create**).
2. Give it a name, e.g. `collab-docs`. Pick the default/closest region.
3. Click create.

### 2.3 Get the connection URL and auth token

On the database's page in the dashboard:

1. Copy the **Database URL** — it looks like `libsql://collab-docs-YOURNAME.turso.io`.
   → this is your **`TURSO_DATABASE_URL`**.
2. Find **Create Token** (sometimes under a "..." menu or a "Tokens"/"Connect"
   section). Generate a token and copy it.
   → this is your **`TURSO_AUTH_TOKEN`**.

> Keep these two values handy — you'll use them twice: once to seed the
> database, and once in Vercel.

---

## Part 3 — Seed the Turso database

You need to create the tables and sample users in your new Turso database. The
easiest way is to run the existing seed script pointed at Turso.

### 3.1 Create a local `.env.local` with your Turso credentials

In the project folder, create a file named `.env.local` containing (paste your
real values):

```
TURSO_DATABASE_URL=libsql://collab-docs-YOURNAME.turso.io
TURSO_AUTH_TOKEN=your-token-here
```

> `.env.local` is git-ignored, so it will **not** be committed.

### 3.2 Run the seed against Turso

```powershell
npm run seed
```

You should see "Seeded 3 users" and "Created example document". This wrote to
**Turso** (not the local file) because the env vars are now set.

> ⚠️ When you're done, you can delete `.env.local` (or keep it — it's ignored).
> If you keep it, your local `npm run dev` will use the Turso database too.

---

## Part 4 — Deploy to Vercel

### 4.1 Import the project

1. Go to <https://vercel.com> and sign up / log in (use GitHub).
2. Click **Add New… → Project**.
3. **Import** your `collab-docs` GitHub repo.
4. Vercel auto-detects Next.js — leave the build settings at their defaults.

### 4.2 Add the environment variables (before deploying)

On the import screen, expand **Environment Variables** and add **both**:

| Name | Value |
|------|-------|
| `TURSO_DATABASE_URL` | `libsql://collab-docs-YOURNAME.turso.io` |
| `TURSO_AUTH_TOKEN` | your token |

(If you already clicked Deploy, add them under **Project → Settings →
Environment Variables**, then redeploy.)

### 4.3 Deploy

Click **Deploy** and wait for the build to finish (~1–2 minutes).

✅ Vercel gives you a live URL like `https://collab-docs-xxxx.vercel.app`.

---

## Part 5 — Verify the live app

1. Open your Vercel URL.
2. You should see the dashboard with the **user switcher** in the top-right.
3. As **Alice**, you should see "Welcome to Collab Docs" under My Documents.
4. Switch to **Bob** → it shows under "Shared with me".
5. Create a document, edit it, refresh — your changes persist (now in Turso).

---

## Part 6 — Finish your submission

1. Paste your **live URL** and **GitHub repo URL** into `SUBMISSION.md`.
2. Fill in any remaining `_[YOUR INPUT]_` notes in `AI-WORKFLOW.md`.
3. Commit and push those edits:

```powershell
git add SUBMISSION.md AI-WORKFLOW.md
git commit -m "Add live URL and final notes"
git push
```

(Vercel will automatically redeploy on push — that's fine.)

---

## Troubleshooting

- **Build fails on Vercel with a Turso error** → an env var is missing or
  misspelled. Check **Settings → Environment Variables** has both
  `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN`, then redeploy.
- **App loads but no users in the dropdown** → you didn't seed the Turso
  database (Part 3), or the seed ran against the local file instead of Turso
  (make sure `.env.local` had the Turso values when you ran `npm run seed`).
- **"TURSO_DATABASE_URL is not set" in production** → the env var isn't set in
  Vercel. Add it and redeploy.
- **Changes to env vars don't take effect** → you must **redeploy** after
  changing environment variables in Vercel.
