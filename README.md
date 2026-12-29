# Codemind Skill

An [Agent Skill](https://docs.claude.com/en/docs/claude-code/skills) that teaches your coding agent to hand routine JavaScript and TypeScript tasks to [Codemind](https://codemindhq.dev/?utm_source=github&utm_medium=skill-repo&utm_campaign=codemind-skill-readme), a remote MCP server. Your agent sends a task and acceptance criteria; Codemind returns tested files.

- **Pricing:** $0.10 per verified build. Failed builds are free. A free allowance is included.
- **Works with:** Claude Code, Cursor, Codex and OpenCode.
- **Stacks:** JavaScript and TypeScript.

## Use it

The Skill lets an agent create its own free account and connect itself, with no key pasted into chat. In Claude Code, install the plugin: `claude plugin marketplace add g-a-l-a-c-t-i-c/codemind-skill`, then `claude plugin install codemind@codemind`. For other agents, copy `skills/codemind/SKILL.md` into your agent's skills folder, or open [codemindhq.dev/agent-setup](https://codemindhq.dev/agent-setup?utm_source=github&utm_medium=skill-repo&utm_campaign=codemind-skill-readme) and paste the one setup prompt it shows.

### Sign in with your account

The Claude Code plugin also adds a server named `codemind-account` at `https://mcp.codemindhq.dev/mcp`. Run `/mcp`, pick it and authenticate in the browser (email link or Google). No API key is needed. Sign-in happens at `accounts.g-a-l-a-c-t-i-c.com`, and requests then go through `mcp.codemindhq.dev`. The approval page lists what you are granting: read it before you approve.

The API-key MCP server is `https://api.codemindhq.dev/mcp` (also listed in the official MCP registry as `dev.codemindhq/codemind`).

## What is in here

| File | Purpose |
|---|---|
| `.claude-plugin/` | Plugin manifest and single-plugin marketplace for Claude Code |
| `skills/codemind/SKILL.md` | The Skill: setup, how to write a task, how to read results and failures |
| `skills/codemind/reference/spec-writing.md` | How to write acceptance criteria that build first time |
| `skills/codemind/reference/tools.md` | Every tool the server exposes |
| `skills/codemind/reference/patch-mode.md` | Changing existing files |
| `skills/codemind/reference/stacks-and-errors.md` | Supported stacks and error codes |
| `skills/codemind/EVALS.md` | Scenarios the Skill was checked against |

Questions: support@codemindhq.dev

## Data

The Skill sends your task, acceptance criteria, any source files you choose to include, and your Codemind API key to `https://api.codemindhq.dev/mcp`, the Codemind service. Codemind stores the task, the files you send, the code it generates and a verification report for the life of your account, and deletes them on request. Creating an account stores an email address. See the [Privacy Policy](https://codemindhq.dev/privacy/). The Skill sends nothing to any other service and is not intended for users under 18.

## License

[MIT](LICENSE). This covers the files in this repository only. The Codemind service is governed by its [Terms](https://codemindhq.dev/terms/), and the Codemind name and logo are not licensed.
