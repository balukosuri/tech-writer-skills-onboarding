# IDE & AI assistants (Track 1)

Writers may use one or more tools. Cover each your team supports; let hires skip tools they already know.

## Tools (default set)

| Tool | Doc placeholder | Video placeholder |
|------|-----------------|-------------------|
| Cursor | `{{DOC_CURSOR_URL}}` | `{{CURSOR_VIDEO_NOTE}}` |
| Claude Code | `{{DOC_CLAUDE_CODE_URL}}` | `{{CLAUDE_CODE_VIDEO_NOTE}}` |
| GitHub Copilot | `{{DOC_COPILOT_URL}}` | `{{COPILOT_VIDEO_NOTE}}` |

## Flow

1. Ask which tools they already use → skip those blocks.
2. For each remaining tool, paste its click-through block (doc + videos together).
3. Hands-on: open **{{REPO_NAME}}** in their primary IDE; drag `{{ONBOARDING_SKILL_PATH}}` into chat.

## Skip gate

If comfortable with all listed IDEs, mark `tracks.ide_assistants.skipped` or `tracks.cursor.skipped` per your progress schema and return to menu.

## Track completion

Done when user acknowledges links for tools they will use (or skipped).
