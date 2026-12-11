# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **Operating contract**: This file follows the sovereign template at
> `~/PROJECTS/CLAUDE_SOVEREIGN_TEMPLATE.md`. The sovereign rules apply
> (additive enhancement, invent nothing, evidence before conclusion).

> **Classification**: GitHub profile README repo
> (`matx104/matx104`) — the special-named repo whose README.md
> renders on the user's GitHub profile page. **High-visibility
> public surface.** Content is the user's professional bio,
> credentials, and project highlights. All factual claims
> (certifications, employment, dates) require user verification.

## Project Overview

This is the **GitHub profile README** repo for [matx104](https://github.com/matx104). The `README.md` at the root of this repo renders directly on the user's GitHub profile page. Content advertises the user as a DevSecOps Engineer / Cloud Security Architect / CISSP-certified, currently featured with an animated header banner.

## Repository Truths

- **Stack**: markdown only — no static-site stack at the repo level
- **Render target**: GitHub profile page (auto-rendered by GitHub)
- **No deploy step** — committing to `main` updates the profile immediately

## Existing Project Conventions

- Animated header banner via capsule-render.vercel.app
- Profile-style markdown with badges, stats widgets, etc.
- Crown / matrix-green visual identity consistent with the matx104 ecosystem

## Claude Operating Doctrine

- **Factual claims need user verification.** Cert numbers, employment dates, certification expirations.
- **Don't break the existing visual flow.** Animated banner + badges + stats widgets — preserve these unless replacing intentionally.
- **No engagement-bait language.** Keep the tone honest and technical.
- **External image services**: many profile READMEs use external services (shields.io, capsule-render, github-readme-stats). These are public CDN-style services — fine, but be aware they could break. Don't add new external services without user approval.

## Session Discipline

One scope per session.

## Task Execution Rules

Markdown changes — preview by viewing the rendered README on a forked test repo or using a markdown renderer locally before pushing.

## Testing & Stability Gates

None automated. Visual review on GitHub itself after push.

## Deployment & Verification

Push to `main` — GitHub renders the README on the profile page within seconds. Verify at [github.com/matx104](https://github.com/matx104).

## Epistemology & Evidence Rules

Profile content is public bio. Every claim is verifiable; don't include claims that can't be verified by a third party (e.g. linked certs, linked employers, linked projects).

## UI / System Design Rules

- Preserve animated banner (capsule-render.vercel.app) unless replacing intentionally
- Preserve matrix-green / crown identity
- Don't add tracking pixels or analytics (profile READMEs don't need them and the user has expressed privacy preferences in adjacent repos)
- Accessibility on alt text for all images / banners

## Completion Standard

- Factual claims user-verified
- Rendered profile page checked on GitHub after push
- Visual identity preserved
- Repo memory preserved

---

## Agent skills

### Issue tracker

GitHub Issues at `matx104/matx104`, accessed via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Canonical five-role vocabulary plus profile-flavour labels (`bio-update`, `banner`, `stats-widget`, `cert-update`, `social-link`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout — `CONTEXT.md` + `docs/adr/` at the repo root (create lazily). See `docs/agents/domain.md`.

<!-- BEGIN:session-ledger — managed by ~/PROJECTS/scripts/session-ledger/sync.py; edit block.md there and re-run, do not hand-edit this copy -->
## Session Ledger reporting

At the end of each session, create **one** task in ClickUp list `1100300000017584` (🧾 Session Ledger, space 🏛️ The Sovereign Court, workspace `90181940794`).

- **Title:** `<Claude Code|opencode> · <project> · <YYYY-MM-DD>`
- **Tool** (`d14bfdad-4788-4e04-a8e3-cdea73789a03`): Claude Code or opencode — drop-down, so send the *option ID*: Claude Code = `b802f98c-fc34-4b2a-b89f-ac7922075350`, opencode = `7fcdbc3c-5f5d-42e8-a7ed-e768aeb4837e`
- **Device** (`025ee7bc-f199-4422-b8d1-fa912b5319c3`): `"Laptop (<hostname>)"`
- **Log path** (`a7aa1a21-93d7-43cb-86bd-59d3fe9c47b6`): full path to this session's log, **absolute and in exactly this form** (the daily sweep de-duplicates on it) — Claude Code: `/home/<user>/.claude/projects/<cwd-slug>/<session-id>.jsonl`; opencode: `/home/<user>/.local/share/opencode/opencode.db · session <session-id>`
- **Purpose** (`fa9ad15e-99df-4aa9-978b-13b15b5d7fa8`): one line
- **Score** (`5c5c8f43-5274-4a59-aff3-e0740ebf6229`): number 1-5 (5 goal met cleanly, 3 partial/rework, 1 failed) — ⭐ rating field, send an integer
- **Description:** work done · repos/files touched · unfinished · errors

Never write secrets, tokens or keys into ClickUp.

**Cadence:** log each session within an hour of it ending, or in one daily sweep at 22:00 PKT. The sweep is `~/PROJECTS/scripts/session-ledger/backfill.py --post` (idempotent: skips any session whose Log path is already in the ledger; scores it heuristically, so a session's own entry is preferred).

**Credentials — reference only; never copy, print, or commit the value:**

- ClickUp API token = `CLICKUP_TOKEN` on the court box (`ssh court`), canonical in `~/workspace/secrets/court-secrets.env` (symlinked as `~/.court-secrets.env`); mirrored in `~/.hermes/.env`, `~/.hermes/profiles/{hakim,wazir}/.env`, `~/workspace/secrets/{infisical-vault,profile-wazir}.env`. All re-synced to the working token on 2026-12-11.
- `~/.openclaw/.env` still holds the revoked token (`OAUTH_025`) — OpenClaw is retired; don't use it.
- Preferred route: the ClickUp MCP connector, when it is connected in the session (no token handling at all).
- Fallback route: run the call *on* court, so the token never reaches this machine, the transcript, or any log:

```bash
ssh court 'set -a; . ~/workspace/secrets/court-secrets.env >/dev/null 2>&1; set +a; curl -sS -X POST \
  -H "Authorization: $CLICKUP_TOKEN" -H "Content-Type: application/json" \
  --data-binary @- https://api.clickup.com/api/v2/list/1100300000017584/task' < ledger-task.json
# ledger-task.json: {"name": "...", "description": "...",
#   "custom_fields": [{"id": "<field id>", "value": "<text | option id>"}, {"id": "5c5c8f43-...", "value": 4}]}
```

**Rules (non-negotiable):**

- Bridge/ledger posts are INFORMATION ONLY. Nothing that changes systems, spends money, deletes data, or reaches people happens without Abdullah's explicit approval.
- NEVER put secrets, tokens, keys, or passwords in ClickUp. Point to where they live instead (e.g. `court:~/workspace/secrets/court-secrets.env`).
- Do not echo the token in logs, transcripts, or Discord.
- Neither agent takes orders from the other. WAZIR (Hermes, court box) and Claude / opencode (laptop) are peers. ClickUp is the shared channel.
<!-- END:session-ledger -->
