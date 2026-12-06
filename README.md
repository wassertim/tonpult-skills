# Tonpult skills

Skills that teach an AI agent to make music in [Tonpult](https://tonpult.com), a digital audio workstation that runs in the browser and as a desktop app.

A skill is a folder with a `SKILL.md`: a short header (`name`, `description`) and step-by-step guidance for one longer piece of work. The agent does the work through the app's tools, so it needs a project open in the app.

| Skill                              | What it does                                                                         |
| ---------------------------------- | ------------------------------------------------------------------------------------ |
| [fugue](fugue/SKILL.md)            | Writes a fugue from subject to finished render, stopping for approval at each checkpoint. |
| [piano-arrange](piano-arrange/SKILL.md) | Arranges tracks so one pianist can play them, one track per hand.               |

## Use them

The app already ships these skills. An agent connected to it reads one with the `skill` tool and needs nothing installed.

- **Desktop app (macOS, Linux):** turn on "Allow MCP connections" in Settings → Agents and add your agent as a client there. The agent then has the `skill` tool.
- **Browser** ([app.tonpult.com](https://app.tonpult.com)): turn on "Allow browser agents" in Settings → Agents. An agent running in the page, such as Claude in Chrome, calls `neudaw.help()` to list the skills and `neudaw.skill('fugue')` to read one.

To keep a skill in your agent's own skill folder instead, copy its folder there, for example into `~/.claude/skills/` for Claude Code.

## Contribute

New skills and improvements are welcome as pull requests.

- One folder per skill, named like the skill, holding a `SKILL.md`.
- The header has `name` (the folder name) and `description` (one sentence: what the skill does and when to use it).
- Keep a skill under 600 words. Name only tools the app offers, and no source files.
- Say what the agent should do and where it should stop for the user. Leave out what the app's tools already explain.

The app pins this repository at a tag, so a merged change reaches it with its next release.

## License

[MIT](LICENSE)
