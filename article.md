# Mounting onboarding for technical writers (not another wiki folder)

Jean-Michel Lemieux recently described joining an **AI-native** company: on day one, an agent set up his environment, pulled repos, linked architecture docs, and surfaced the Slack threads that actually mattered. After three days he felt like he’d been there a year — not because he was superhuman, but because the **scavenger hunt for context was gone**.

He suggested we stop calling that “onboarding” and call it **mounting** — like attaching a distributed filesystem called **institutional memory**, instead of drip-feeding links for six months.

Technical writing teams are moving the same direction: docs plus **agent skills** in the IDE. New hires still get a PDF, a Confluence tree, three workshop recordings, and “ask Sarah.” That is the old model wearing new tools.

This kit is my answer for **writing teams** who already maintain skills — in a dedicated repo or inside a documentation repo.

---

## What I built

A **plug-and-play onboarding kit** you can host on GitHub and copy into your own repo:

| Piece | What it does |
|-------|----------------|
| **IDE skill template** | New hire drags one `SKILL.md` into chat in **Cursor**, **Claude Code**, or **GitHub Copilot** and picks a track |
| **Reference templates** | Placeholders for your IDE guides, courses, mandatory team skills, repo layout |
| **Agent setup prompt** | Interviews your TW lead and fills placeholders from *your* URLs |
| **Checklist** | Rollout steps so nothing is forgotten |

Four tracks, in the order writers actually ramp:

1. **IDE & AI assistants** — Cursor, Claude Code, GitHub Copilot (skip what they already know)
2. **Agent skills courses** — what a skill is, then optional “how we build skills” material
3. **Your team’s mandatory skills** — each skill tied to its governing guide and optional skill-building workshop
4. **Repo walkthrough** — where skills live in Git (whole skills repo or a folder in a doc repo)

Progress saves locally (`~/.cursor/your-team-progress.json`) so hires resume without pinging anyone for “where was that link?”

---

## Why I built it

| Pain today | What mounting changes |
|------------|------------------------|
| Mentor becomes a search engine | Mentor for judgment; agent for repeated “where is…?” |
| Same questions every hire | Answers encoded once in the skill |
| Doc + video in different places | Agent pastes **Doc** and **Video** together in chat |
| Writers learn tools *after* onboarding | Track 1 teaches the IDE they will use *with* the skills in tracks 3–4 |

AI-native documentation is not only “write for LLMs.” It is also **how you load a new human into the system** that already uses those tools.

---

## What problem it solves

- **For the new writer:** One front door. Menu, links, resume — less tab chaos and less “sorry, wrong Confluence space.”
- **For the existing team:** Less repetitive Slack. Buddies stay for exceptions, politics, and “is this page worth fixing?”
- **For the TW lead:** Templates + agent prompt turn scattered bookmarks into a maintainable skill once, then update `links.md` when URLs change.

It does **not** replace your style guide, access requests, or manager check-ins. It replaces the **fifth time** someone explains which workshop goes with which skill.

---

## Is this even necessary?

**Honest answer:** If you hire one writer a year and one person loves live walkthroughs, you might not need this.

**It starts to pay off when:**

- You maintain **agent skills** writers must use daily
- Hires use **more than one IDE** or assistant
- Onboarding material lives in **five systems** (wiki, LMS, Slack, Git, recordings)
- Senior writers are tired of being the **link vending machine**

If your team has no skills repo (or skills folder in a doc repo) yet, build that first. This kit assumes you already have something to mount *onto*.

Traditional onboarding is a **slow drip** of context. Mounting is **attach institutional memory once**, then let the agent serve the right slice when the hire asks.

---

## How to set it up (simple)

1. **Fork or copy** this folder into your GitHub org (no private URLs in the public copy).
2. **Pick repo layout** — dedicated skills repo *or* skills under e.g. `tools/agent-skills/` in a doc repo → see [references/repo-layout-template.md](references/repo-layout-template.md).
3. **Copy templates** into your repo at `{{ONBOARDING_SKILL_PATH}}` (default `skills/onboarding/`).
4. **Run** [agent-setup-prompt.md](agent-setup-prompt.md) in **Cursor, Claude Code, or GitHub Copilot** — answer questions about your docs, videos, skills, and channels.
5. **Review** filled files; run through [CHECKLIST.md](CHECKLIST.md).
6. **Tell new hires:** clone the repo, open their IDE (**Cursor / Claude Code / Copilot**), drag the onboarding skill into chat, start with track 1.

Detailed mechanics: [what-why-how.md](what-why-how.md).

---

## How the skill works (when a writer uses it)

The onboarding skill is **IDE-agnostic**: same `SKILL.md` and `references/` folder; the writer uses whichever assistant your team supports. Track 1 is where they learn the tools; tracks 2–4 teach skills and the repo.

```mermaid
flowchart TD
  subgraph hire [New technical writer]
    A[Clone team repo]
    B[Open Cursor, Claude Code, or GitHub Copilot]
    C[Drag onboarding SKILL.md into chat]
  end

  subgraph skill [Onboarding skill]
    D[Load progress JSON if it exists]
    E[Show 4-track menu]
    F{Pick track}
    G1[Track 1: IDE assistants]
    G2[Track 2: Agent skills courses]
    G3[Track 3: Mandatory team skills]
    G4[Track 4: Repo walkthrough]
    H[Read references/links + click-through-index]
    I[Paste Doc + Video in chat]
    J[Wait for acknowledgment]
    K[Update progress JSON outside repo]
  end

  A --> B --> C --> D --> E --> F
  F --> G1 --> H
  F --> G2 --> H
  F --> G3 --> H
  F --> G4 --> H
  H --> I --> J --> K
  K --> E
```

```mermaid
sequenceDiagram
  participant W as Writer
  participant IDE as Cursor / Claude Code / Copilot
  participant S as Onboarding skill
  participant R as references/ in repo
  participant P as ~/.cursor/progress.json

  W->>IDE: Drag SKILL.md into chat
  IDE->>S: Activate skill instructions
  S->>P: Read last completed step
  S->>W: Menu — tracks 1–4
  W->>S: "Track 1 — I use Cursor already, skip it"
  S->>R: Load ide-assistants + click-through blocks
  S->>W: Paste Claude Code doc + videos
  W->>S: "Got it"
  S->>P: Save tracks.ide_assistants progress
  S->>W: Another track or exit?
```

### Written example (first session)

Below is what a new hire might see in **Cursor**, **Claude Code**, or **GitHub Copilot** after dragging `skills/onboarding/SKILL.md` into chat. Names and URLs are examples — your filled kit uses your team’s links.

---

**Agent**

Welcome. I loaded your onboarding progress (day 1, track not started).

**Pick a track:**

| # | Track |
|---|--------|
| 1 | IDE & AI assistants — Cursor, Claude Code, Copilot |
| 2 | Agent skills courses |
| 3 | Your team’s mandatory skills |
| 4 | Repo walkthrough |

Blocked on internal docs? Say so.

---

**Writer**

Track 1. I already use Cursor daily — skip Cursor. I need Claude Code and Copilot.

---

**Agent**

Skipping Cursor.

**Claude Code**

**Doc:** [Team Claude Code guide](https://docs.example.com/claude-code)

**Videos:**

- Part 1 — workspace and projects (45 min)
- Part 2 — skills and repo context (40 min)

Open your team repo in Claude Code when you are ready. Say **done** when finished.

---

**Writer**

Done with Claude Code. Copilot next.

---

**Agent**

**GitHub Copilot**

**Doc:** [Team Copilot for docs writers](https://docs.example.com/copilot-docs)

**Videos:** No recording for this topic — doc only.

Say **done** when finished, or ask for Track 2.

---

**Writer**

Done. Track 3 — style skill first.

---

**Agent**

**Style guide validator (step 1 of 3)**

**Governing guide (what this skill enforces):** [Company style guide](https://docs.example.com/style)

**Skill-building:** [How we built the style guide skill](https://recordings.example.com/style-skill-workshop) (52 min)

**In repo:** `skills/style-guide-validator/` · Command: `/style-guide-validator`

This skill checks prose against the style guide — not templates or SEO.

Reply when you have opened the guide or watched the workshop.

---

**Writer**

Opened the guide. What’s next?

---

**Agent**

Next mandatory skill: **template checker** (step 2 of 3). I will paste that block when you say **ready**.

*(Session ends or continues — progress file remembers Track 1 complete and Track 3 step 1 done.)*

---

**What the writer did not do:** hunt Slack for “which video was for Copilot?” or ask a senior writer to resend the style-guide workshop. The skill paired **doc + video + repo path** in one thread, in order.

---

## Onboarding as an AI-native docs example

Product docs are shifting toward structures agents can use: clear tasks, stable headings, explicit prerequisites. **Onboarding is the same idea applied to people.**

| AI-native docs | This onboarding kit |
|----------------|----------------------|
| One canonical source per topic | `references/links.md` as source of truth |
| Agent retrieves the right chunk | Skill pastes the right block from click-through index |
| Human edits the corpus, not every chat | TW lead maintains templates; hire consumes via agent |
| Reduces “where is that page?” | Reduces “where is that recording / skill / command?” |

Your team already documents *products* for agents and readers. Mounting asks: **do we document how to join the team the same way?**

---

## Optional: Gemini Gem

If some hires do not use **Cursor, Claude Code, or GitHub Copilot**, see [../gemini-onboarding-gem/](../gemini-onboarding-gem/) — same knowledge, query-in-chat instead of drag-in skill. The plug-and-play kit and the Gem are separate; use one or both.

---

## License

Use and adapt in your own repositories. Attribution appreciated, not required.
