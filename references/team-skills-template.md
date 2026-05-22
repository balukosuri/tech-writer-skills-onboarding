# Your team's skills (Track 3)

## What this track is

Onboard new writers to **mandatory agent skills** your technical writing team maintains under `{{SKILLS_ROOT_PATH}}` in `{{REPO_NAME}}`.

This is **not** a generic “read style/template/SEO wiki” track. Each step is one **team skill** with:

1. **Governing material** — the style guide, template standard, or rules doc the skill implements (what writers must know to use the skill correctly).
2. **Skill craft material** (optional) — workshop or doc on **how the team created, tested, and finalized** that skill.
3. **Repo hook** — folder under `{{SKILLS_ROOT_PATH}}` and slash command if your repo has one.

## Mandatory skills order

Configure in `{{TEAM_SKILLS_ORDER}}`, for example:

1. `{{TEAM_SKILL_1_NAME}}` — e.g. style guide validator
2. `{{TEAM_SKILL_2_NAME}}` — e.g. template checker
3. `{{TEAM_SKILL_3_NAME}}` — e.g. discoverability / SEO skill

Add or remove skills in `links.md` and `click-through-index.md`.

## Per-step flow

For each skill in order:

1. Paste that skill’s block from click-through-index.
2. Explain in one sentence: *This skill enforces [governing doc]. The workshop shows how we built it.*
3. Wait for acknowledgment.
4. Add skill id to `tracks.reading.completedPages` (e.g. `style-guide-skill`, `template-skill`).

## Come-back prompts (after all mandatory skills)

1. What does each mandatory skill check or do?
2. When would you run one skill vs the full pipeline (`{{FULL_PIPELINE_DESCRIPTION}}`)?
3. Where do full rules live (`REFERENCE.md`, `references/`, etc.)?

## Track completion

`completedPages` includes every id in `{{TEAM_SKILLS_ORDER}}` and come-back prompts are answered.
