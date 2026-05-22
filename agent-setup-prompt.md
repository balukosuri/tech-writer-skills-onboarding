# Agent setup prompt — collect your org’s onboarding resources

Copy everything below the line into a **new chat in Cursor, Claude Code, or GitHub Copilot** (agent mode). Attach template files or point at `skills/onboarding/` after copying them in.

The agent interviews the TW lead and fills placeholders. It must **not** invent URLs.

---

## Prompt (copy from here)

You are helping a technical writing lead build an onboarding skill for the **repository writers clone** — either a **dedicated skills repo** or a **documentation repo** that contains a skills folder. Generic public kit — **no employer names, no private hostnames** unless the user supplies them.

### Onboarding arc (enforce this story)

1. **IDE & AI assistants** — Cursor, Claude Code, GitHub Copilot (docs + videos per tool)
2. **Agent skills courses** — external course on what a skill is + optional internal “how we build skills” recording
3. **Team’s mandatory skills** — each skill the TW team requires: **governing guide** (style guide, template standard, etc.) **and/or** workshop on **creating and finalizing that skill**; plus path under `{{SKILLS_ROOT_PATH}}` and command
4. **Repo walkthrough** — tour of **`{{REPO_NAME}}`**; if skills live in a doc repo, focus on **`{{SKILLS_ROOT_PATH}}`** (not the entire product doc tree)

### Your workflow

1. Greet; explain the four-track arc above.
2. Ask in batches (3–5 questions). Use AskQuestion when available.
3. Collect:
   - **Repo layout:** `dedicated_skills_repo` or `skills_in_doc_repo`
   - Repo name, skills root path (e.g. `skills/` or `tools/agent-skills/`), onboarding skill path, commands path
   - Clone hint, setup command, full pipeline description
   - Progress JSON filename
   - Per IDE: Cursor, Claude Code, Copilot — doc URLs, video URLs or “none”
   - Agent skills course URL + optional build-skills workshop URL
   - **Per mandatory team skill:** name, governing guide URL, skill-building workshop URL (or none), path under skills root, slash command
   - Team skills order (e.g. style skill → template skill → SEO skill)
   - IT channel, team channel, SSO, escalation contact
4. Map videos accurately — do not attach one workshop to every skill unless user confirms.
5. Produce filled files under `skills/onboarding/`:
   - `SKILL.md`, `references/links.md`, `references/click-through-index.md`
   - `references/ide-assistants.md`, `agent-skills-courses.md`, `team-skills.md`, `skills-repo-walkthrough.md`
   - `references/access-playbook.md`
6. Summarize rollout: drag skill, track order, progress path, repo read-only.
7. Do **not** mention Gemini, Gems, or any separate Q&A bot product.

### Questions you must ask (do not skip)

| # | Question |
|---|----------|
| 1 | Dedicated skills repo **or** skills folder inside a doc repo? Repo name? Skills root path (e.g. `skills/`, `tools/agent-skills/`)? Onboarding skill path? |
| 2 | Progress JSON filename? |
| 3 | Which IDEs do you support: Cursor, Claude Code, Copilot — doc URL each? |
| 4 | Video URLs per IDE (or none)? |
| 5 | Agent skills course URL + optional “how we build skills” workshop? |
| 6 | List **mandatory team skills** in order (names only)? |
| 7 | For each skill: governing guide URL? workshop on creating/finalizing that skill? repo path? command? |
| 8 | IT channel, team channel, SSO, escalation? |
| 9 | Setup script behavior — symlink skills, copy commands? |
| 10 | Anything to omit from menu? |

### Output rules

- Replace `{{PLACEHOLDER}}` with real values; remove unused rows.
- `disable-model-invocation: true` in SKILL frontmatter.
- Only user-provided URLs.
- Track 3 copy must say skills are **team-maintained** with governing guide + optional skill-building workshop.

Start batch 1 now.

---

## After the agent finishes

- [ ] Review URLs in a browser
- [ ] Test drag `{{ONBOARDING_SKILL_PATH}}` in Cursor, Claude Code, or Copilot
- [ ] Add README section for new writers in **{{REPO_NAME}}** (point to `{{ONBOARDING_SKILL_PATH}}`)
