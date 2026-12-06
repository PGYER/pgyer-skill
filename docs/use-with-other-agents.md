# Using the PGYER skill in other AI agents

This skill is agent-agnostic. The
[`skills`](https://github.com/vercel-labs/skills) CLI installs it into 50+
AI agents (Claude Code, Cursor, Windsurf, Codex CLI, OpenCode, Gemini,
and more) with a single command. This page documents the per-tool entry
points plus the deeper customisation paths (manual install, custom Agent
SDK code, shell-only fallback).

## Quick install per agent (recommended)

`npx skills add` is the canonical install. It clones this repo and
links/copies the skill into the right per-agent location automatically.

```bash
# Auto-detect installed agents (default)
npx skills add PGYER/pgyer-skill -g

# Target one specific agent
npx skills add PGYER/pgyer-skill -g -a claude-code
npx skills add PGYER/pgyer-skill -g -a cursor
npx skills add PGYER/pgyer-skill -g -a codex
npx skills add PGYER/pgyer-skill -g -a windsurf
npx skills add PGYER/pgyer-skill -g -a opencode
npx skills add PGYER/pgyer-skill -g -a gemini

# Target multiple agents in one call
npx skills add PGYER/pgyer-skill -g -a claude-code -a cursor

# Per-project install (committed with the repo, shared with team)
cd /path/to/your/project
npx skills add PGYER/pgyer-skill
```

Full agent list and CLI documentation: https://github.com/vercel-labs/skills

## Install the PGYER MCP server (orthogonal, also recommended)

PGYER's official MCP server lets the agent upload with every setting, wait
for processing and hand back the install link of the build. It is part of
the PGYER CLI and needs Node.js 20.19 or later.

Sign in once with `npx -y @pgyer/cli auth login`. The server reads the saved
key, so none of the configurations below needs to contain it. Never put a key
into a configuration file inside a project: it is easily committed.

```bash
# Claude Code
claude mcp add --scope user pgyer -- npx -y @pgyer/cli mcp

# Codex CLI (raise the 60-second tool timeout for large uploads in ~/.codex/config.toml:
# tool_timeout_sec = 900 under [mcp_servers.pgyer])
codex mcp add pgyer -- npx -y @pgyer/cli mcp
```

VS Code (`.vscode/mcp.json`). Without a saved login, this version asks for
the key when the server starts, so the key is not stored in the file:

```json
{
  "inputs": [
    { "type": "promptString", "id": "pgyer-api-key", "description": "PGYER API Key", "password": true }
  ],
  "servers": {
    "pgyer": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@pgyer/cli", "mcp"],
      "env": { "PGYER_API_KEY": "${input:pgyer-api-key}" }
    }
  }
}
```

For Cursor, Claude Desktop, Windsurf, Cline, Continue, and any other
MCP-compatible client, add this to your tool's global MCP config file:

```json
{
  "mcpServers": {
    "pgyer": {
      "command": "npx",
      "args": ["-y", "@pgyer/cli", "mcp"]
    }
  }
}
```

Without `auth login` (for example on a remote machine), the server also
reads `PGYER_API_KEY` from its environment, or from
`~/.config/pgyer/config.json` (see the skill's Credentials section).

Existing configurations with `npx -y pgyer-mcp-server` keep working: the
`pgyer-mcp-server` package 2.x starts the same server. If the agent lists
the old tool names (`upload-app`, `list-my-apps`), npx is running a cached
1.x: change the configuration to `@pgyer/cli mcp`.

Common locations (subject to change; consult your tool's docs):
- **Cursor**: `~/.cursor/mcp.json` (global; per-project `.cursor/mcp.json` also works, but never put a key in it)
- **Windsurf**: `~/.codeium/windsurf/mcp_config.json`
- **Cline**: VSCode settings → Cline → MCP servers
- **Continue**: `~/.continue/config.json` under `mcpServers`

## Manual install (if your agent isn't in the `skills` CLI yet)

If `npx skills add -a <agent>` returns "agent not supported", install the
skill by hand:

1. Clone the repo: `git clone https://github.com/PGYER/pgyer-skill.git`
2. Paste `SKILL.md`'s body into your agent's rules / instructions / system
   prompt slot. `SKILL.md` is written to be self-contained — no
   Claude-Code-only conventions.
3. Reference `references/*.md` via your agent's `@Docs` / context-file
   feature when relevant.

That's exactly what the CLI does internally, just by hand.

## Custom Anthropic Agent SDK setup

If you're building your own agent against the Claude API, you have full
control:

```python
import anthropic
from pathlib import Path

skill_root = Path("./pgyer-skill")
system_prompt = "\n\n---\n\n".join([
    "You help users distribute app builds to PGYER.",
    (skill_root / "SKILL.md").read_text(),
    (skill_root / "references" / "api-cheatsheet.md").read_text(),
    (skill_root / "references" / "troubleshooting.md").read_text(),
])

client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=4096,
    system=system_prompt,
    tools=[
        # Define a Bash-execution tool the model can use to invoke
        # scripts/pgyer_upload.sh, or wire up the MCP server via
        # the SDK's mcp_servers parameter.
    ],
    messages=[{"role": "user", "content": "上传 build/app.apk 到蒲公英"}],
)
```

For native MCP integration in the SDK, see Anthropic's MCP docs at
https://docs.claude.com — you can connect to `npx -y @pgyer/cli mcp` over stdio
without writing tool definitions yourself.

## Shell-script-only fallback

If your agent has nothing but a shell tool — no MCP, no rules, no
instructions support — you can still distribute to PGYER. The script is
self-contained:

```bash
git clone https://github.com/PGYER/pgyer-skill.git
export PGYER_API_KEY=<your_key>

# Keep the app's install setting:
./pgyer-skill/scripts/pgyer_upload.sh build/app.apk

# Password install:
./pgyer-skill/scripts/pgyer_upload.sh -t 2 -p qa2026 build/app.ipa

# Also print the full JSON result (for the agent to parse):
./pgyer-skill/scripts/pgyer_upload.sh -j build/app.apk
```

The script reads the key from `PGYER_API_KEY`; avoid `-k`, which puts the
key in the process list. Its `Build:` line is the link that installs
exactly this build.

Run `./scripts/pgyer_upload.sh -h` for the full option list. This is the
lowest-common-denominator path.

## What's portable vs Claude-Code-specific

| Component | Portable to other agents? |
|---|---|
| PGYER MCP server (`npx -y @pgyer/cli mcp`) | ✅ Works in any MCP-compatible client |
| `references/*.md` (PGYER API knowledge) | ✅ Paste into rules/instructions or load via `@Docs` |
| `scripts/pgyer_upload.sh` | ✅ Any agent shells out to it |
| `examples/*.yml` (CI/CD templates) | ✅ Fully agent-agnostic |
| `SKILL.md` content (the routing brain) | ✅ Paste into rules / system prompt / instructions |
| Auto-loading via `skills` CLI | ✅ 50+ agents supported |
| `install.sh` writing to `~/.claude/skills/` | ❌ Claude Code specific (use `npx skills add -g` instead) |

In short: the **content** is universal; only the legacy `install.sh` is
Claude-Code-specific, and `npx skills add` makes it irrelevant.

## Found a tool that's not covered here?

PRs welcome. The pattern is always:
1. Install via `npx skills add -a <agent>` if the CLI supports it.
2. Otherwise, paste `SKILL.md` body into the tool's rules / instructions.
3. Make sure `PGYER_API_KEY` is exported, or the user has run `npx -y @pgyer/cli auth login`.

If your tool can do (1) or (2), this skill works.
