# Working with Claude on ContentPulse

A plain-language guide for the owner. Claude: follow this too.

## Where things live
- **GitHub** (`rsaad-ops/contentpulse`) is the master copy of every file and its history.
  Nothing is stored on the owner's computer; Claude works on a temporary cloud copy.
- **Netlify** (`upsmrtcontent`) builds and runs the live site from GitHub.
- **Keys and passwords** live only in Netlify, Supabase or `.env.local`. Never in chat,
  never in code.
- Chats can be deleted safely: decisions and progress are kept in these files.

## The documents
| File | What it holds | Who reads it |
|---|---|---|
| `CLAUDE.md` | Rules, owner profile, status, where we left off | Claude, automatically, every chat |
| `SPEC.md` | **What** we build: features and decisions | Owner and Claude |
| `PLAN.md` | **How** it's built: architecture, phases | Claude |
| `docs/SETUP.md` | Owner's step-by-step setup and troubleshooting | Owner |
| `.claude/skills/ship-change/SKILL.md` | Claude's checklist before saving a change | Claude |
| `AGENTS.md` | Note: this Next.js version is new, check its docs | Claude |

Claude updates the files after a change, only when something lasting changed
(a decision, the architecture, a setup step, the status).

## The routine for every change
**One change = one chat = one branch = one pull request.**
1. Start a new session on claude.ai/code with this repository (from `main`, once it exists).
2. Describe one change: what, why, and what "done" looks like.
3. Claude builds it, runs the checks (typecheck, lint, tests, build), updates docs, saves.
4. Say **"open a pull request"**. Netlify makes a preview site: test there.
5. Happy → on GitHub click **Merge pull request**. Not happy → ask for fixes in the same
   chat, or close the pull request. Broke something → **Revert** on GitHub, or publish the
   previous deploy in Netlify → Deploys.

Big ideas: ask "make a plan first and split it into small steps", one chat per step.

Useful phrases: "explain first, don't change anything yet" · "make a plan before coding" ·
"check the Netlify logs for errors" · "open a pull request" · "update CLAUDE.md with this decision".

## Maintenance
- **Weekly:** System status on Overview all ✅? Inngest dashboard → Runs: any failures?
- **Monthly (one chat):** "Monthly check-up: check package security updates, review the
  last 30 days of error logs, report what to fix." Check Anthropic, Firecrawl and SerpApi bills.
- **Every few months:** rotate keys (new key → Netlify → redeploy → delete the old one).
- **Content:** every month or two, look at what performs best in GA4 / Search Console and
  ask Claude to adjust topic planning; update Brand & settings as the voice evolves.

## Don'ts
- Don't edit files by hand on GitHub; ask Claude so changes go through the checks.
- Don't merge without testing the preview.
- Don't paste keys or passwords into any chat.
- Don't run several chats on the same feature at once.

## Starting a similar project
1. Write half a page: what, for whom, 3–5 must-haves, what it connects to, what it must never do.
2. Create a private GitHub repository **with a README** (so `main` exists); protect `main`
   (Settings → Branches → require a pull request).
3. Create the needed accounts up front; connect Netlify to `main` with Deploy Previews on,
   and visitor protection on non-production deploys only.
4. First chat, planning only: ask Claude to ask its questions, then write `SPEC.md`,
   `PLAN.md`, `CLAUDE.md`, a `ship-change` skill and `docs/SETUP.md`. Review `SPEC.md`.
5. Build phase by phase, one chat each; add keys as each phase needs them.
6. Early extras: GitHub Actions checks on pull requests, a cloud environment setup script.
Shortcut: copy this project's `CLAUDE.md`, skill and this guide as a starting template.
