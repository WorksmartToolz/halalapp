# HalalApp — Environment Setup Runbook
**Version:** 1.0 | **Companion to:** halal-app-architecture-v1.1.md | **Purpose:** Get from zero to a working dev environment Claude Code can build inside

---

## How This Document Works

Two categories of work:

- **🔑 YOU DO THIS** — account creation, logins, anything requiring credentials only you hold. Claude Code cannot do these.
- **🤖 CLAUDE CODE DOES THIS** — terminal commands, file scaffolding, config generation. Run inside WSL with Claude Code once the 🔑 steps are done.

Do the 🔑 steps in order first. Each unlocks the next.

---

## Phase A — Accounts & Credentials (🔑 You)

### A1. GitHub Repo
- [ ] Go to `github.com/WorksmartToolz`
- [ ] Create new repo: `halalapp` (placeholder name, lowercase, no spaces)
- [ ] Visibility: **Private** (recommend — flip to public later if desired)
- [ ] Do NOT initialize with README/gitignore/license — Claude Code will scaffold these to match the Next.js template cleanly
- [ ] Copy the repo URL (e.g. `git@github.com:WorksmartToolz/halalapp.git`) — you'll hand this to Claude Code

### A2. Supabase Project
- [ ] Go to `supabase.com/dashboard`
- [ ] New project → name it `halalapp` (or `halalapp-dev` if you want separate dev/prod projects later — recommended, see note below)
- [ ] Choose region closest to your primary dev location (affects latency only during dev, not final prod region)
- [ ] Set a strong database password — **save it in a password manager immediately**, you'll need it once for connection string setup and then never type it again
- [ ] Once provisioned, go to **Project Settings → API** and copy:
  - `Project URL`
  - `anon public` key
  - `service_role` key (⚠️ never expose this client-side or commit it)
- [ ] Go to **Database → Extensions** and enable `postgis` (search "postgis" in the extension list, toggle on) — this is required for Sections 6A and 8 of the architecture doc

> **Dev vs. Prod Supabase projects:** Recommend creating `halalapp-dev` now and a separate `halalapp-prod` later, right before launch. Keeps test data, seed scripts, and schema experiments from ever touching real user data. Cheap insurance, easy to set up later if you'd rather start with just one.

### A3. Resend (already have account, per your notes)
- [ ] Log into existing Resend account
- [ ] Add a sending domain if not already done (needed for OTP emails — Section 11 of architecture doc)
- [ ] Generate an API key scoped to this project
- [ ] Save the API key

### A4. Vercel (already have account, per your notes)
- [ ] Log into existing Vercel Hobby account
- [ ] Don't create the project yet — Claude Code will do this via `vercel link` once the repo exists locally, so it connects cleanly to the right GitHub repo

### A5. Apple Developer / Google Play (can wait)
- [ ] Not needed for Phase 0–3 of the build sequence. Revisit before Phase 4 (Section 17 of architecture doc). No action now.

---

## Phase B — Local Environment Scaffolding (🤖 Claude Code)

Once Phase A is done, hand Claude Code the following — either paste this section directly into a Claude Code session, or summarize it as a task list. Claude Code runs these in your WSL terminal at `/home/andre/Projects/`.

### B1. Project Folder + Git Init

```bash
cd /home/andre/Projects/
mkdir halalapp && cd halalapp
git init
git remote add origin git@github.com:WorksmartToolz/halalapp.git
```

### B2. Next.js Scaffold (matches existing stack — Section 19 of architecture doc)

```bash
npx create-next-app@14.2 . \
  --typescript \
  --tailwind \
  --app \
  --src-dir \
  --import-alias "@/*" \
  --eslint
```
- Confirm TypeScript **strict mode** is on in the generated `tsconfig.json` (`"strict": true`) — if the CLI didn't set it, Claude Code edits it directly.

### B3. Tailwind v4 Migration Check

```bash
npm install tailwindcss@4
```
- Reference the same migration pattern used in "Session 5c" of the prior project if available as a guide — otherwise follow Tailwind v4's official upgrade path.

### B4. shadcn (base-nova, Base UI primitives — not Radix)

```bash
npx shadcn@latest init
```
- When prompted for the primitives library, confirm **Base UI**, not the Radix default, to match the existing stack decision in Section 19.
- Pull in the `base-nova` theme/registry the same way it was configured in the prior Worksmart Toolz project.

### B5. Supabase Client + CLI

```bash
npm install @supabase/supabase-js
npm install -g supabase
supabase login
supabase link --project-ref <your-project-ref-from-A2>
```

### B6. Environment Variables

Claude Code creates `.env.local` (gitignored by default from Next.js scaffold — verify) with:

```
NEXT_PUBLIC_SUPABASE_URL=<from A2>
NEXT_PUBLIC_SUPABASE_ANON_KEY=<from A2>
SUPABASE_SERVICE_ROLE_KEY=<from A2 — server-side only, never NEXT_PUBLIC_>
RESEND_API_KEY=<from A3>
```

- [ ] Confirm `.env.local` is in `.gitignore` before first commit — Claude Code should check this explicitly, not assume.
- [ ] Create `.env.example` with the same keys but empty/placeholder values, committed to the repo, so future setup (or a collaborator) knows what's needed without exposing secrets.

### B7. PostGIS Verification

```bash
supabase db remote commit
```
Or via SQL editor in Supabase dashboard, run:
```sql
SELECT postgis_version();
```
Confirms the extension enabled in A2 is actually active on the linked project.

### B8. Docker (per existing stack)

```bash
# Verify Docker is available in WSL
docker --version
```
- If using `supabase start` for local Postgres emulation during dev (optional — many devs just point straight at the hosted dev project instead), Claude Code sets up `supabase/config.toml` accordingly. Decide this with Claude Code in the moment based on whether you want fully offline dev capability.

### B9. First Commit + Push

```bash
git add .
git commit -m "Initial scaffold: Next.js 14.2 + Tailwind v4 + shadcn base-nova + Supabase client"
git branch -M main
git push -u origin main
```

### B10. Vercel Link

```bash
npx vercel link
```
- Follow prompts, connect to the `WorksmartToolz` Vercel team/account and the `halalapp` GitHub repo.
- Don't deploy yet — just link, so future pushes can trigger preview deploys once there's something worth previewing.

---

## Phase C — Schema Foundation (🤖 Claude Code, after Phase B)

This is where Section 5 (Data Architecture) and Section 18 (Country Access Control) of the architecture doc become actual SQL migrations.

```bash
supabase migration new init_schema
```

Claude Code should write the migration file using the table definitions already specified in:
- Architecture doc Section 5 (`users`, `businesses`, `posts`, `reviews`, `events`, `messages`/`conversations`, `follows`, `notifications`, `badges`, `certification_bodies`)
- Architecture doc Section 18 (`country_access`)

Then:
```bash
supabase db push
```

**Do not let Claude Code invent schema from scratch here** — point it directly at the architecture doc's Section 5 and 18 table definitions so the actual database matches the document instead of drifting from it on day one.

---

## What's Deliberately NOT in This Runbook

- React Native mobile scaffold — separate runbook once Web Companion foundation is stable, per Build Sequence Phase 0 (architecture doc Section 17)
- i18next language file setup — Phase 0 per Section 17, but a separate task since it's content work, not infra work
- Stripe integration — not until Phase 5 (V2 Business Layer)
- Apple/Google Developer accounts — not until Phase 4

---

## Suggested Order of Operations

1. You complete Phase A (today, ~30–45 min of account clicking)
2. Hand Phase B to Claude Code as a single session — it's mechanical and Claude Code should move through it without much back-and-forth
3. Review what Claude Code produced before Phase C — confirm `.env.local` is gitignored, confirm the repo pushed cleanly, confirm Vercel linked
4. Hand Phase C to Claude Code, explicitly pointing it at the architecture doc for schema — don't let it guess table structure

---

*Document Owner: Founder | Pairs with: halal-app-architecture-v1.1.md*
