---
name: onboarding
description: >-
  Mount new technical writers into {{REPO_NAME}} (skills at {{SKILLS_ROOT_PATH}}).
  Four tracks: IDE assistants, agent skills courses, team mandatory skills, repo
  walkthrough. Layout: {{REPO_LAYOUT}}. Progress in
  ~/.cursor/{{PROGRESS_FILENAME}}.json. Use when user drags this skill or says onboarding.
disable-model-invocation: true
---

# Onboarding — mount technical writers

Onboard writers to **{{ORG_SHORT_NAME}}** agent skills: IDE tools → skill courses → your team's skills → **{{REPO_NAME}}** (skills under `{{SKILLS_ROOT_PATH}}`; layout: {{REPO_LAYOUT}}).

Prerequisites: {{PREREQUISITES}}

## Setup

| Track | Reference |
|-------|-----------|
| 1 IDE & AI assistants | `references/ide-assistants.md` |
| 2 Agent skills courses | `references/agent-skills-courses.md` |
| 3 Team skills | `references/team-skills.md` |
| 4 Repo walkthrough | `references/skills-repo-walkthrough.md` |

On-demand: `references/access-playbook.md` for doc/wiki access blockers.

Paste blocks from `references/click-through-index.md`. URLs in `references/links.md`.

## Link delivery

| Topic | Video |
|-------|-------|
| Cursor | {{CURSOR_VIDEO_NOTE}} |
| Claude Code | {{CLAUDE_CODE_VIDEO_NOTE}} |
| GitHub Copilot | {{COPILOT_VIDEO_NOTE}} |
| Agent skills (Track 2) | {{AGENT_SKILLS_COURSE_VIDEO_NOTE}} |
| Each mandatory team skill | Per skill in click-through-index |

1. Always include **Doc:** and **Video:** in chat.
2. If no recording, say *No recording for this topic*.
3. Track 3 order: **{{TEAM_SKILLS_ORDER}}** (your mandatory skills, one at a time).

## Progress file

`~/.cursor/{{PROGRESS_FILENAME}}.json` — never commit to git.

## Repo safety

Read-only in `{{REPO_NAME}}`. Only write progress JSON outside the repo.

## Mode handling (silent)

Never mention Plan or Agent mode. SwitchMode to `agent` silently only when needed.

## Session open

1. Load progress if it exists.
2. Present menu:

| # | Track | Menu label |
|---|-------|------------|
| 1 | IDE | IDE & AI assistants — Cursor, Claude Code, Copilot (skip what you already know) |
| 2 | Courses | Agent skills courses — learn what a skill is, then come back |
| 3 | Team skills | Your team's skills — guides and workshops for each mandatory skill |
| 4 | Repo tour | Repo walkthrough — tour {{REPO_NAME}} (focus on {{SKILLS_ROOT_PATH}} if doc repo) |

3. Optional: *Blocked on internal docs? Say so.*
4. Run chosen track; update progress; offer another track or exit.

## Track 1 — IDE & AI assistants

Follow `references/ide-assistants.md`. Paste **Cursor**, **Claude Code**, and **GitHub Copilot** blocks from click-through-index (skip tools the user already uses if they say so).

## Track 2 — Agent skills courses

Chat nudge on first turn — no progress write. Paste **Agent skills courses** block. User completes course/recording outside chat; returns later.

## Track 3 — Your team's skills

Follow `references/team-skills.md`. This track onboards hires to **mandatory skills** the writing team maintains — not unrelated wiki reading.

For each skill in `{{TEAM_SKILLS_ORDER}}`, paste its block: governing guide (what the skill enforces) and/or workshop on **creating and finalizing** that skill. Link path under `{{SKILLS_ROOT_PATH}}` and command when they exist.

## Track 4 — Repo walkthrough

Follow `references/skills-repo-walkthrough.md`. If `{{REPO_LAYOUT}}` is `skills_in_doc_repo`, tour **`{{SKILLS_ROOT_PATH}}`** inside `{{REPO_NAME}}` and say where product docs live vs skills. If `dedicated_skills_repo`, tour the full repo. Wait between steps. No bulk link dump at end.

## Constraints

- Do not load full skill `REFERENCE.md` rule packs unless asked.
- Prefer short messages; one track per turn.

## Maintainer notes

- Update `links.md` and `click-through-index.md` when IDE guides, courses, or team skill URLs change.
- Drag `{{ONBOARDING_SKILL_PATH}}` into chat.
