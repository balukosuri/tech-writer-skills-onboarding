# Implementation checklist (TW lead)

## Repository setup

- [ ] Choose repo layout: dedicated skills repo **or** skills folder in doc repo (see [references/repo-layout-template.md](references/repo-layout-template.md))
- [ ] Create onboarding at `{{ONBOARDING_SKILL_PATH}}` (often `skills/onboarding/` or `tools/agent-skills/onboarding/`)
- [ ] Copy templates; rename files (drop `-template`)
- [ ] Run [agent-setup-prompt.md](agent-setup-prompt.md) or fill placeholders manually
- [ ] Verify no private employer branding if open-sourcing

## Track content

- [ ] **Track 1:** Cursor, Claude Code, Copilot docs (and videos if any)
- [ ] **Track 2:** Agent skills course + optional “how we build skills” workshop
- [ ] **Track 3:** Every **mandatory team skill** has governing guide + optional skill-building workshop URL
- [ ] **Track 4:** Walkthrough matches layout — full repo (dedicated) or **`{{SKILLS_ROOT_PATH}}`** only (doc repo)

## Quality checks

- [ ] Governing guides match what each skill actually enforces
- [ ] Skill-building workshops are labeled correctly (not swapped between skills)
- [ ] Videos not duplicated on unrelated topics

## IDE onboarding skill (Cursor / Claude Code / Copilot)

- [ ] Progress path: `~/.cursor/{{PROGRESS_FILENAME}}.json`
- [ ] Repo safety: read-only in `{{REPO_NAME}}`
- [ ] Menu labels match four-track arc

## Rollout

- [ ] README in `{{REPO_NAME}}`: new writers drag `{{ONBOARDING_SKILL_PATH}}`
- [ ] Announce in `{{TEAM_CHANNEL}}`
- [ ] Onboarding buddy named for judgment questions (agent handles links)

## Maintenance

- [ ] Owner for `references/links.md` when IDE guides, courses, or team skills change
