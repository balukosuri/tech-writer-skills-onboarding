# Plug-and-play onboarding kit

Mount new technical writers into your **agent skills** and **IDE workflow** — without rebuilding onboarding from scratch every hire.

**Read first:** [article.md](article.md) — what this is, why it exists, whether you need it, and a [mermaid + chat example](article.md#how-the-skill-works-when-a-writer-uses-it) of the writer experience.

**Go deeper:** [what-why-how.md](what-why-how.md) — tracks, progress file, repo layouts, safety rules.

---

## What’s in this folder

| File | Use |
|------|-----|
| [article.md](article.md) | Short story + AI-native framing (share on GitHub / blog) |
| [SKILL-template.md](SKILL-template.md) | Copy → your `skills/onboarding/SKILL.md` (or path in doc repo) |
| [agent-setup-prompt.md](agent-setup-prompt.md) | Paste into Cursor, Claude Code, or Copilot; agent interviews you and fills placeholders |
| [CHECKLIST.md](CHECKLIST.md) | TW lead rollout checklist |
| [references/](references/) | Templates for links, tracks, repo layout |

---

## Quick start (TW lead)

### 1. Copy the kit into your repo

```bash
# Example: dedicated skills repo
mkdir -p your-repo/skills/onboarding/references
cp SKILL-template.md your-repo/skills/onboarding/SKILL.md
cp references/*-template.md your-repo/skills/onboarding/references/
# Rename each file: drop `-template` from the filename
```

**Skills inside a doc repo?** Use your team’s path instead, e.g. `tools/agent-skills/onboarding/`. See [references/repo-layout-template.md](references/repo-layout-template.md).

### 2. Run the setup agent

1. Open **Cursor, Claude Code, or GitHub Copilot** (agent/chat mode).
2. Open [agent-setup-prompt.md](agent-setup-prompt.md) and copy everything below the `---` line into a new chat.
3. Attach your copied `skills/onboarding/` folder (or equivalent).
4. Answer the interview: repo layout, IDE doc URLs, workshop videos, mandatory team skills, Slack/IT channels.
5. Review generated `SKILL.md` and `references/*.md` — fix any wrong video-to-skill pairing.

### 3. Fill placeholders (if not using the agent)

Replace every `{{PLACEHOLDER}}` in:

- `SKILL.md`
- `references/links.md`
- `references/click-through-index.md`
- Track files: `ide-assistants.md`, `agent-skills-courses.md`, `team-skills.md`, `skills-repo-walkthrough.md`, `access-playbook.md`

### 4. Roll out

- [ ] Complete [CHECKLIST.md](CHECKLIST.md)
- [ ] Add a **New writers** section to your repo README: drag `{{ONBOARDING_SKILL_PATH}}` into Cursor, Claude Code, or Copilot
- [ ] Announce in your team channel; name an onboarding buddy for judgment questions only

---

## Quick start (new hire)

1. Clone your team’s repo (skills repo or doc repo with skills folder).
2. Open the repo in **Cursor, Claude Code, or GitHub Copilot** (whichever your team uses).
3. Drag **`skills/onboarding/SKILL.md`** (or your team’s path) into chat.
4. Pick a track from the menu:
   - **1** — IDE & AI assistants
   - **2** — Agent skills courses
   - **3** — Your team’s mandatory skills
   - **4** — Repo walkthrough
5. Come back anytime — progress is saved outside git at `~/.cursor/{{PROGRESS_FILENAME}}.json`.

Blocked on internal docs? Say so in chat; the skill will use the access playbook.

---

## Four tracks (recommended order)

```
IDE tools  →  What is a skill?  →  Your team's skills  →  Where skills live in Git
```

| Track | Covers |
|-------|--------|
| 1 | Cursor, Claude Code, GitHub Copilot |
| 2 | External agent-skills course + optional build-skills workshop |
| 3 | Each mandatory skill: governing guide + optional “how we built it” workshop |
| 4 | Repo tour — full skills repo **or** `{{SKILLS_ROOT_PATH}}` in a doc repo |

---

## Repo layouts supported

| Layout | `{{REPO_LAYOUT}}` | Skills live at |
|--------|-------------------|----------------|
| Dedicated skills repository | `dedicated_skills_repo` | e.g. `skills/` at repo root |
| Skills inside documentation repo | `skills_in_doc_repo` | e.g. `tools/agent-skills/` |

Details: [references/repo-layout-template.md](references/repo-layout-template.md).

---

## Maintainer tips

- **Source of truth:** `references/links.md` — update when URLs or mandatory skills change.
- **Videos:** Pair each recording to the correct topic only (see click-through-index).
- **Public fork:** Remove employer names, private hostnames, and internal channel names before publishing.
- **Optional:** [Gemini onboarding Gem](../gemini-onboarding-gem/) for hires who do not use Cursor, Claude Code, or Copilot.

---

## Contributing

PRs welcome with **placeholders only** — no private URLs or employer-specific branding in shared templates.
