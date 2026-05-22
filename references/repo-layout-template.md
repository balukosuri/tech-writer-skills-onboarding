# Repo layout (choose one — fill during setup)

Many writing teams store agent skills in different places. Pick the pattern that matches your team and set placeholders once in `links.md` and `SKILL.md`.

## Pattern A — Dedicated skills repository

Skills (and usually slash commands) live in a repo whose **primary purpose** is the team’s agent toolkit.

| Placeholder | Example |
|-------------|---------|
| `{{REPO_LAYOUT}}` | `dedicated_skills_repo` |
| `{{REPO_NAME}}` | `acme-tw-agent-skills` |
| `{{SKILLS_ROOT_PATH}}` | `skills/` |
| `{{ONBOARDING_SKILL_PATH}}` | `skills/onboarding/SKILL.md` |
| `{{COMMANDS_PATH}}` | `commands/` |
| `{{SETUP_COMMAND}}` | `./setup.sh` (symlinks to `~/.cursor/skills/`) |

**Track 4 focus:** The whole repo — README, every skill folder, setup script, optional dashboards.

## Pattern B — Skills inside a documentation repository

Skills live **alongside** guides, templates, and doc source in the team’s **doc repo**. Writers clone one repo for both content and tooling.

| Placeholder | Example |
|-------------|---------|
| `{{REPO_LAYOUT}}` | `skills_in_doc_repo` |
| `{{REPO_NAME}}` | `acme-product-docs` |
| `{{SKILLS_ROOT_PATH}}` | `tools/agent-skills/` or `.cursor/skills/` or `internal/cursor-skills/` |
| `{{ONBOARDING_SKILL_PATH}}` | `tools/agent-skills/onboarding/SKILL.md` |
| `{{COMMANDS_PATH}}` | `tools/cursor-commands/` or `commands/` |
| `{{SETUP_COMMAND}}` | `./tools/setup-skills.sh` or `./setup.sh` |

**Track 4 focus:** Find **`{{SKILLS_ROOT_PATH}}`** inside the larger repo — do not tour unrelated product doc trees unless you add an optional step. Explain: “Docs live elsewhere in this repo; your skills live here.”

## What stays the same

- Tracks 1–3 do not depend on repo layout.
- Progress file still lives outside git: `~/.cursor/{{PROGRESS_FILENAME}}.json`
- Onboarding skill is still **read-only** in the repo
- Mandatory team skills still use governing guide + optional skill-building workshop per skill

## Agent setup question

Ask the TW lead: *“Are skills in their own repository, or in a folder inside your documentation repo? What is the path to `skills/`?”*
