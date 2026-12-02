# Setting up ¡Ñam! on a new Mac

Checklist for moving development of ¡Ñam! (Weekly Menu in code) to a new machine. Written in
December 2026, when Laura moved off the old Mac.

It has two readers: Laura, who does the steps that need her accounts, and Claude, which
picks the project up in a new conversation on the new Mac. Claude: start with
[For Claude: first session on the new Mac](#for-claude-first-session-on-the-new-mac).

> This repository is **public**. Nothing in this file is a secret, and nothing secret
> should be added to it. Keys and passwords live in the `.env` files and the password
> manager.

## 1. What comes over from the old Mac by hand

Everything else is in GitHub. These are the only things that are not:

| What | Where on the old Mac | Notes |
|---|---|---|
| `.env` | repo root | DEV Supabase URL and anon key, DEV Amplitude key. Without it the app does not start locally. |
| `supabasecred.env` | repo root | PRODUCTION Supabase URL and anon key. Only needed for one-off checks against prod. |
| Claude's project memory | `~/.claude/projects/<encoded repo path>/memory/` | Six Markdown files. See [step 5](#5-claudes-memory). |
| Global Claude instructions | `~/.claude/CLAUDE.md` | Holds the rule that PR text in `lauragargar-maker` repos is written in English. |

Move the two `.env` files over a secure channel (AirDrop or the password manager), never by
email or chat. Both are gitignored, so they will not be committed by accident.

Not needed: `node_modules/`, `.claude/worktrees/`, `.claude/settings.local.json` (only
work-related gcloud permissions), `.DS_Store` files, Claude session history.

The design handoffs, user research, favicon sources and the revised starter catalog used to
be untracked on the old Mac. They were committed in PR #33, so they come with the clone.

## 2. Tools

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

```bash
brew install node gh supabase/tap/supabase
```

The old Mac ran Node 24 and npm 11. Any current Node LTS should work; if something odd
happens with the build, match Node 24 first.

Git identity (use the personal email, not the work one):

```bash
git config --global user.name "Laura Garcia"
```

```bash
git config --global user.email "<personal email>"
```

## 3. Accounts and sign-ins

### GitHub

```bash
gh auth login
```

Sign in as **`lauragargar-maker`**. Only that account can push to this repo. If a work
account is also signed in on the new Mac, check that the personal one is active, or pushes
fail with a 403:

```bash
gh auth status
```

```bash
gh auth switch -u lauragargar-maker
```

### Supabase CLI

```bash
supabase login
```

Used to query either project from the terminal
(`supabase db query --linked --project-ref <ref> "<sql>"`). If it says
`Invalid access token`, check for a stale `SUPABASE_ACCESS_TOKEN` in `~/.zshrc`: on the old
Mac one overrode the login. Do not copy the old `~/.zshrc` across without removing it.

### Web dashboards

Nothing is migrated in these, but check you can sign in before you need them:

- **Vercel**: hosts production and deploys on merge to `main`. Holds the production
  `VITE_*` variables.
- **Supabase**: two projects, dev and production.
- **Amplitude**: EU-region organisation, separate dev and prod projects.
- **Cloudflare**: the Turnstile widget that guards sign-in.

## 4. Clone, configure, run

```bash
git clone https://github.com/lauragargar-maker/weekly-meal-planner.git ~/Documents/PersonalCodeProj/WeeklyMenu
```

```bash
cd ~/Documents/PersonalCodeProj/WeeklyMenu && npm install
```

Copy `.env` and `supabasecred.env` into the repo root. Then:

```bash
npm run dev
```

The app should open on `http://localhost:5173` against the **dev** Supabase project. Sign in
with the emailed 6-digit code.

If sign-in fails with a captcha error: the old `.env` has no `VITE_TURNSTILE_SITE_KEY`, which
only works while captcha protection is off in the dev Supabase project. Either add the
Turnstile test site key `1x00000000000000000000AA` to `.env`, or the real site key, as
described in `SETUP.md`.

Before starting work, confirm the checks pass:

```bash
npm test
```

```bash
npm run lint
```

```bash
npm run build
```

`.claude/launch.json` is committed, so Claude Code's preview pane can start the dev server
(`weeklymenu-dev`) and the production preview (`weeklymenu-preview`) without extra setup.

## 5. Claude's memory

Claude Code keeps project memory in a folder named after the repo's absolute path, with `/`
replaced by `-`. The old Mac's user was `a0817418`, so the folder there was:

```
~/.claude/projects/-Users-a0817418-Documents-PersonalCodeProj-WeeklyMenu/memory/
```

On the new Mac the username, and therefore the folder name, will probably differ. So:

1. Clone the repo first (step 4) and open one Claude Code session in it. That creates the
   new project folder under `~/.claude/projects/`.
2. Copy the six memory files into that new folder's `memory/` subfolder:
   `MEMORY.md`, `user-prefers-spanish.md`, `weeklymenu-deploy.md`,
   `weeklymenu-supabase-envs.md`, `weeklymenu-beta-status.md`, `github-account.md`.
3. Copy `~/.claude/CLAUDE.md` to the same place on the new Mac.
4. Start a new conversation so the memory loads.

If the memory files get lost, the next section has what Claude needs to rebuild them.

## For Claude: first session on the new Mac

Read this whole file, then:

1. **Check the memory loaded.** If the six files from step 5 are not in your memory index,
   ask Laura for them before rebuilding from scratch. If they are lost for good, write new
   memories from the facts below and from `docs/beta-plan.md` and `docs/redesign-plan.md`.
2. **Check the setup**, and report what is missing rather than working around it:
   - `.env` exists in the repo root and `VITE_SUPABASE_URL` points at the dev project (the
     production URL is the one in `supabasecred.env`).
   - `gh auth status` shows `lauragargar-maker` as the active account.
   - `npm install`, `npm test`, `npm run lint` and `npm run build` pass.
   - The dev server starts from `.claude/launch.json` and the sign-in screen renders.
3. **Tell Laura** what is working and what she still has to do from this list.

### Facts to carry over

These are the non-obvious things the old Mac's memory held. None of them can be read off the
code.

- **Language.** Talk to Laura in Spanish. Code, commits and new files under `docs/` are in
  English. `docs/beta-plan.md` and `docs/redesign-plan.md` are in Spanish and stay that way;
  do not take them as the style to match. PR titles, descriptions and comments are in
  English. The app UI is in Spanish.
- **Naming.** Users see the app as **¡Ñam!**; the code and repo still say Weekly Menu.
- **Merging is deploying.** Vercel deploys the frontend automatically when a PR merges into
  `main`. There is no manual step and no GitHub Actions deploy (the only workflow is the
  weekly-menu cron, which is disabled). So database migrations are timed around the merge:
  one that *adds* something the new frontend needs runs **before** the merge; one that
  *removes* something the old frontend still writes runs **after** it. Ask: which version of
  the app breaks if this runs right now?
- **Two Supabase projects.** Dev and production are separate projects, told apart only by
  `VITE_SUPABASE_URL`. The local `.env` points at dev. Every migration in
  `supabase/migrations/` is applied by hand in the SQL Editor, in **both** projects, dev
  first. Their data differs: a dish in one catalogue may not exist in the other, so check any
  by-name data patch against the environment it will run in. Dev has little history, so an
  empty past week there is usually missing data, not a bug.
- **SQL Editor traps.** It warns "creates a table without enabling Row Level Security" on any
  statement starting with `WITH`, even a plain `INSERT … SELECT`: a false positive. Check RLS
  with `select relname, relrowsecurity from pg_class where relname = '<table>';` and do not
  let the editor add its own RLS statements. It also does not show `RAISE NOTICE` output.
- **Build-time variables.** Vite inlines `VITE_*` at build time. Changing one in Vercel needs
  a redeploy, and a missing one ships an empty value silently (analytics just stops).
- **Amplitude is EU-region.** The SDK uses `serverZone: 'EU'`. A key from a US-region project
  fails with a misleading "Invalid API key".
- **Status.** The redesign, analytics (Amplitude with session replay), in-app feedback and all
  ten must-haves of the open beta are in production. Since November 2026 signup is open to
  everyone behind a Cloudflare Turnstile check. Product KPIs are in `docs/product-kpis.md`;
  the backlog and decisions in `docs/redesign-plan.md` and `docs/beta-plan.md`.
- **Handoff folders.** `Redesign - handoff docs/` and `Design handoff - new onboarding/` hold
  the Claude Design handoffs the redesign and onboarding were built from. `User Research/`
  holds the user research notes.
