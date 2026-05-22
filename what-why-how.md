# Mounting onboarding for technical writers (AI-native)

> **Short version:** [article.md](article.md) — story, problem, “is this necessary?”  
> **Setup steps:** [README.md](README.md) — copy, agent prompt, rollout.

## What this is

**Mounting** means loading institutional memory in one session instead of a six-month drip feed of “ask Sarah” and “there’s a Confluence page somewhere.”

This kit gives you:

- An **IDE skill** (drag into chat in Cursor, Claude Code, or GitHub Copilot) with a four-track menu
- **Placeholder templates** for IDE guides, agent-skills courses, team skill materials, and repo layout (dedicated skills repo **or** skills in a doc repo)
- An **agent prompt** that interviews *you* (the TW lead) and outputs filled-in files for your repo

New hires drag one skill, pick a track, get links in chat, and resume where they left off via a local progress file — not scattered bookmarks.

## Why bother (AI-native framing)

| Old onboarding | Mounted onboarding |
|----------------|-------------------|
| PDF + wiki graveyard | Agent presents the right link *when* they need it |
| Mentor as search engine | Mentor for judgment; agent for repetition |
| Same questions every hire | Skill encodes answers once |
| Context switching (Slack, wiki, LMS, Git, three IDEs) | One chat, ordered tracks, doc + video together |

Technical writers maintain **agent skills** in a dedicated repo or inside a **documentation repo**. Onboarding should teach **IDE → how skills work → your team’s skills → where skills live in Git** — not a random pile of wiki pages.

## How it works

```mermaid
flowchart LR
  lead[TW lead] -->|fills templates| repo[Home repo]
  hire[New hire] -->|drags SKILL.md| agent[IDE agent]
  agent -->|reads| progress["~/.cursor/progress.json"]
  agent -->|pastes| links[Docs and videos in chat]
```

### Four tracks (recommended order)

The arc mirrors how a writer actually ramps:

1. **IDE & AI assistants** — Cursor, Claude Code, GitHub Copilot (your internal guides + any workshops)
2. **Agent skills courses** — external “what is a skill?” training + optional recording on building skills
3. **Your team’s skills** — mandatory skills writers must use (e.g. style guide skill): link each skill to **its** style guide *or* workshops on **creating and finalizing** that skill
4. **Repo walkthrough** — tour of **`{{REPO_NAME}}`** (full repo or **`{{SKILLS_ROOT_PATH}}`** inside a doc repo)

Tracks can be reordered via placeholders; keep the **IDE → courses → team skills → repo** story clear in copy.

### Track 3 is not “read random wiki guides”

Track 3 onboards hires to **skills your team owns** under `{{SKILLS_ROOT_PATH}}` (whether that is a whole repo or a folder in a doc repo). For each mandatory skill, provide:

| Material type | Purpose |
|---------------|---------|
| Governing guide | The style guide, template standard, or checklist the skill enforces |
| Skill-building workshop | Recording or doc on how the team authored, tested, and shipped that skill |
| Repo path | `{{SKILLS_ROOT_PATH}}{{SKILL_FOLDER}}/` and slash command if any |

Example: a **style guide validator** skill → link the team style guide **and/or** “How we built the style guide skill” workshop.

### Where teams keep skills (two common layouts)

| Layout | Typical setup |
|--------|----------------|
| **Dedicated skills repo** | Repo exists only for agent skills + commands + setup script |
| **Skills in a doc repo** | Same Git repo as product/docs content; skills under `tools/agent-skills/`, `.cursor/skills/`, or similar |

The kit uses placeholders `{{REPO_NAME}}`, `{{SKILLS_ROOT_PATH}}`, and `{{REPO_LAYOUT}}` so either pattern works. See [references/repo-layout-template.md](references/repo-layout-template.md).

### Track 4 is the home repository

The walkthrough tours **`{{REPO_NAME}}`**. For a **doc repo**, focus on **`{{SKILLS_ROOT_PATH}}`** — not every docs folder. For a **dedicated skills repo**, tour the whole repository. Steps cover: repo context, what a skill is, mandatory skills, commands vs skill folders, setup script, optional tooling.

### Progress file (outside the repo)

Path example: `~/.cursor/{{PROGRESS_FILENAME}}.json`

- Tracks completed steps per hire
- **Never committed to git**
- Skill reads it on each session and resumes

### Repo safety

The onboarding skill **only reads** `{{REPO_NAME}}` (especially `{{SKILLS_ROOT_PATH}}`). It updates progress JSON in the user’s home directory. It does **not** edit skill files unless the hire explicitly runs your setup script themselves.

## Who does what

| Role | Action |
|------|--------|
| TW lead | Clone kit, run agent setup prompt, commit filled onboarding under `{{ONBOARDING_SKILL_PATH}}` |
| Maintainer | Update `references/links.md` when URLs or mandatory skills change |
| New hire | Drag skill into chat, follow tracks in order |

## What you need before you start

- A **Git repo** writers clone — dedicated skills repo **or** doc repo containing `{{SKILLS_ROOT_PATH}}`
- Internal guides for **Cursor, Claude Code, GitHub Copilot** (or subset your team uses)
- External agent-skills course URL
- Per **mandatory team skill**: governing doc URL + optional “how we built this skill” workshop URL
- Slack or support channels (`{{IT_CHANNEL}}`, `{{TEAM_CHANNEL}}`)

## Next steps

1. Read [references/repo-layout-template.md](references/repo-layout-template.md) and pick **Pattern A** (dedicated repo) or **Pattern B** (skills in doc repo)
2. Copy [SKILL-template.md](SKILL-template.md) → `{{ONBOARDING_SKILL_PATH}}` (default `skills/onboarding/SKILL.md`)
3. Copy `references/*-template.md` files and rename (drop `-template`); include `repo-layout.md` notes in `links.md`
4. Run [agent-setup-prompt.md](agent-setup-prompt.md) in Cursor, Claude Code, or GitHub Copilot
5. Share [CHECKLIST.md](CHECKLIST.md) with your team

## Contributing back

Open PRs with **placeholders only** — no private URLs, no employer names, no internal channel names.
