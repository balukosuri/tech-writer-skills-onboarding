# Links template (maintainer source of truth)

Replace every `{{PLACEHOLDER}}`. Agent pastes markdown in chat — users never open this file.

## IDE & AI assistants (Track 1)

| Tool | Doc | Video(s) |
|------|-----|----------|
| Cursor | {{DOC_CURSOR_URL}} | {{CURSOR_VIDEO_URLS_OR_NONE}} |
| Claude Code | {{DOC_CLAUDE_CODE_URL}} | {{CLAUDE_CODE_VIDEO_URLS_OR_NONE}} |
| GitHub Copilot | {{DOC_COPILOT_URL}} | {{COPILOT_VIDEO_URLS_OR_NONE}} |

## Agent skills courses (Track 2)

| Label | URL |
|-------|-----|
| {{COURSE_AGENT_SKILLS_LABEL}} | {{COURSE_AGENT_SKILLS_URL}} |
| {{VIDEO_BUILDING_SKILLS_LABEL}} | {{VIDEO_BUILDING_SKILLS_URL}} |

## Mandatory team skills (Track 3)

Repeat block per skill. Example columns — add rows as needed.

| Team skill | Governing guide (what skill enforces) | Skill-building workshop (how team created/finalized skill) | Repo folder | Command |
|------------|----------------------------------------|------------------------------------------------------------|-------------|---------|
| {{TEAM_SKILL_1_NAME}} | {{TEAM_SKILL_1_GUIDE_URL}} | {{TEAM_SKILL_1_WORKSHOP_URL_OR_NONE}} | `{{TEAM_SKILL_1_PATH}}` | `{{TEAM_SKILL_1_CMD}}` |
| {{TEAM_SKILL_2_NAME}} | {{TEAM_SKILL_2_GUIDE_URL}} | {{TEAM_SKILL_2_WORKSHOP_URL_OR_NONE}} | `{{TEAM_SKILL_2_PATH}}` | `{{TEAM_SKILL_2_CMD}}` |
| {{TEAM_SKILL_3_NAME}} | {{TEAM_SKILL_3_GUIDE_URL}} | {{TEAM_SKILL_3_WORKSHOP_URL_OR_NONE}} | `{{TEAM_SKILL_3_PATH}}` | `{{TEAM_SKILL_3_CMD}}` |

**Order for Track 3:** {{TEAM_SKILLS_ORDER}}

## Internal access

| Label | Value |
|-------|-------|
| SSO / apps portal | {{SSO_PORTAL_URL}} |
| IT support | `{{IT_CHANNEL}}` |
| Team channel | `{{TEAM_CHANNEL}}` |
| Escalation | {{ESCALATION_CONTACT}} |

## Home repository (skills location)

| Label | Value |
|-------|-------|
| Layout | `{{REPO_LAYOUT}}` — `dedicated_skills_repo` or `skills_in_doc_repo` |
| Repo name | {{REPO_NAME}} |
| Skills root path | `{{SKILLS_ROOT_PATH}}` |
| Onboarding skill | `{{ONBOARDING_SKILL_PATH}}` |
| Commands path | `{{COMMANDS_PATH}}` |
| Clone hint | {{REPO_CLONE_HINT}} |
| Setup command | {{SETUP_COMMAND}} |
| Full pipeline | {{FULL_PIPELINE_DESCRIPTION}} |
| Product docs path (doc repo only) | {{PRODUCT_DOCS_PATH_OR_NONE}} |

Copy filled values into `click-through-index.md`.
