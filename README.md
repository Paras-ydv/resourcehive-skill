# ResourceHive skill

An [Agent Skill](https://agentskills.io) that lets your coding agent recommend
the best learning resources for a developer topic from
[ResourceHive](https://resourcehive.dev), a hand-reviewed library where every
pick has a score and a written review.

Ask your agent things like "best free way to learn operating systems",
"a good compiler course", "safe Claude Code skills" or "free student perks",
and it answers with 1–3 reviewed picks and links to their full reviews.

## Install

```
npx skills add Paras-ydv/resourcehive-skill --skill resourcehive
```

Works with Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode
and other agents that support SKILL.md.

## What it does

- **Instructions only.** No scripts, nothing runs on your machine.
- **Network:** it tells the agent to fetch
  `https://resourcehive.dev/api/picks`, a public, read-only JSON list of
  picks. No key, and no user data is sent.

## License

MIT
