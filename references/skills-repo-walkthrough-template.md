# Repo walkthrough (Track 4)

## What this track is

Interactive tour of **`{{REPO_NAME}}`** — the repository writers clone for onboarding.

| Layout | What to tour |
|--------|----------------|
| `dedicated_skills_repo` | The whole repo is the skills toolkit (README, `{{SKILLS_ROOT_PATH}}`, commands, setup). |
| `skills_in_doc_repo` | The **doc repo** — focus on **`{{SKILLS_ROOT_PATH}}`** where skills live; briefly note where product docs live if helpful, but do not dump the entire doc tree. |

Say clearly: *“Your agent skills live under `{{SKILLS_ROOT_PATH}}`. Onboarding skill path: `{{ONBOARDING_SKILL_PATH}}`.”*

Wait for acknowledgment between steps. Resume from `tracks.repo_walkthrough.lastStep` if interrupted.

## Suggested steps

| Step | lastStep | Explain | Hands-on |
|------|----------|---------|----------|
| 1 | `repo_context` | Dedicated skills repo vs skills folder in doc repo — set expectations | Open repo root; find `{{SKILLS_ROOT_PATH}}` |
| 2 | `what_is_skill` | `SKILL.md` + optional `REFERENCE.md` or `references/` | Open any skill under `{{SKILLS_ROOT_PATH}}` |
| 3 | `mandatory_skills` | Each mandatory team skill (Track 3 list) | Match governing guides to folders |
| 4 | `commands_vs_skills` | `{{COMMANDS_PATH}}` vs `{{SKILLS_ROOT_PATH}}` | Try `{{EXAMPLE_COMMAND}}` if applicable |
| 5 | `readme` | Clone, setup, how to invoke skills | README or `{{SKILLS_ROOT_README}}` |
| 6 | `setup_script` | Symlink/copy behavior for your layout | Run `{{SETUP_COMMAND}}` if user agrees |
| 7 | `optional_tooling` | Dashboards, validators, etc. | Optional |

If `{{REPO_LAYOUT}}` is `skills_in_doc_repo`, step 1 must state that **product documentation** and **agent skills** may share a repo but writers should treat `{{SKILLS_ROOT_PATH}}` as their tooling home.

End after step 7 — return to menu. No bulk link dump.
