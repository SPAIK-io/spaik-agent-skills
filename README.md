# SPAIK Agent Skills

A small set of agent skills we use every day at [SPAIK](https://spaik.io), shared with workshop participants. Each skill is a plain-markdown instruction set your coding agent can follow — no dependencies, no setup beyond copying a folder.

A *skill* is nothing magical: a `SKILL.md` file that tells your agent how to do one job well. The point of sharing these is not the skills themselves — it's the pattern. Once you've used one, build your own.

## The skills

| Skill | What it does |
|---|---|
| [`grill-me`](./grill-me) | Interviews you relentlessly about a plan or design until every assumption is resolved. Use before you build. |
| [`folder-cleanup`](./folder-cleanup) | Systematically cleans up any folder: inventory, dedupe, categorize, restructure — never deletes without your confirmation. |
| [`session-retro`](./session-retro) | A hard, honest retrospective on a presentation or workshop you gave, based on the transcript. Writes the lessons back into your materials. |
| [`meeting-debrief`](./meeting-debrief) | Turns a meeting transcript plus three questions to you into an updated page in a markdown knowledge base your agent maintains. |
| [`advisor-board`](./advisor-board) | Convenes a board of 16 well-known business thinkers (synthesized from their public work) to challenge a strategic decision from every angle. |

Together they cover one loop: **challenge the plan → do the work → learn from how it went.**

## Install

### Claude Code

Copy a skill folder into your skills directory:

```bash
git clone https://github.com/SPAIK-io/spaik-agent-skills.git
cp -r spaik-agent-skills/grill-me ~/.claude/skills/
```

Then invoke it with `/grill-me` or just describe the task — Claude activates it automatically.

### OpenAI Codex CLI

Codex reads instructions from `AGENTS.md`. Either paste the content of a `SKILL.md` into your project's `AGENTS.md`, or reference it:

```markdown
<!-- AGENTS.md -->
When I ask you to grill me on a plan, follow the instructions in skills/grill-me/SKILL.md.
```

### Gemini CLI

Same pattern via `GEMINI.md`: paste or reference the `SKILL.md` content.

### Any other agent

`SKILL.md` is plain markdown. Paste it into the context and say "follow this".

## Also from our kitchen

| Skill | What it does |
|---|---|
| [`lenny-coach`](https://github.com/jochemspaik/lenny-coach) | A startup coach built on all 305 episodes of Lenny's Podcast — full transcripts included, so advice comes with exact quotes. Lives in its own repo (26 MB of transcripts). |

Install it the same way: clone that repo and copy the folder into your skills directory.

## Build your own

The fastest way to learn what makes a skill good: open one of these files and notice that it's just clear instructions — when to activate, the workflow step by step, and the rules that keep quality up. Start from a task you do more than once a week, write down how you'd brief a sharp colleague on it, and save that as `SKILL.md`.

## License

MIT — use, adapt, share.
