# About 

This repository works as my vault of [Cursor](https://cursor.com) agent skills.

## What are skills? 👩🏻‍💻

Skills are markdown files (`SKILL.md`) the agent reads on demand to gain specialized knowledge it wouldn't otherwise have: project scaffolding recipes, team conventions, tool-specific workflows, etc. See the [Cursor docs](https://docs.cursor.com/context/rules) for details.

## Skills 🤹🏻‍♀️

| Skill | Description |
|-------|-------------|
| [`pw-setup`](skills/pw-setup/SKILL.md) | Scaffold a Playwright E2E project with pnpm, Biome, Husky, commitlint, and dotenv |

## Using a skill on your machine

Skills must be placed in `~/.cursor/skills/` to be available across all your projects.

Copy the skill directory you want:

```bash
cp -r skills/<skill-name> ~/.cursor/skills/
```

Example (`pw-setup` skill):

```bash
cp -r skills/pw-setup ~/.cursor/skills/
```

Cursor picks up new skills automatically — no restart needed. The agent will start applying the skill whenever the trigger conditions in its description are met. ✨

