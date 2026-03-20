# Dock0 Claude Skill

Official Claude Code skill for [Dock0](https://dock0.dev), the platform for deploying and monetizing MCP servers.

## What Is Dock0?

Dock0 helps MCP server authors ship production endpoints without building their own billing and access layer.

With Dock0, you can:

- connect an existing remote MCP server and put a managed paid proxy in front of it
- deploy a stdio MCP server from GitHub onto Dock0-managed infrastructure
- issue API keys for private access or let users create their own keys for public listings
- charge per MCP call with wallet-based billing
- earn payouts as a server author through Stripe Connect

Relevant product links:

- Website: [dock0.dev](https://dock0.dev)
- Dashboard: [app.dock0.dev](https://app.dock0.dev)
- Public directory: [app.dock0.dev/directory](https://app.dock0.dev/directory)

## What This Repository Contains

This repository contains the official `SKILL.md` for Claude Code. Installing it gives Claude the right product-specific context, commands, and configuration patterns to help with:

- deploying an MCP server on Dock0
- monetizing an existing MCP server with per-call pricing
- configuring API keys and public listings
- wiring Dock0 endpoints into Claude Desktop, Claude Code, and Cursor
- managing wallet balance, earnings, payouts, and deployment lifecycle actions

## Install In Claude Code

### macOS / Linux

```bash
mkdir -p ~/.claude/skills/dock0
curl -fsSL https://raw.githubusercontent.com/cynsta/dock0-claude-skill/main/SKILL.md -o ~/.claude/skills/dock0/SKILL.md
```

### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\\.claude\\skills\\dock0" | Out-Null
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/cynsta/dock0-claude-skill/main/SKILL.md" -OutFile "$HOME\\.claude\\skills\\dock0\\SKILL.md"
```

After installation, ask Claude Code something like:

- `Deploy my MCP server on Dock0`
- `Monetize my existing MCP server with Dock0`
- `Help me configure a Dock0 MCP endpoint in Claude Code`

## Repository Layout

- `SKILL.md`: the Claude Code skill definition and operating guide

## Notes

- The skill assumes the `dock0` CLI is available when Claude needs to suggest or reference Dock0 CLI commands.
- The repository is intentionally minimal so the skill can be consumed directly from GitHub raw content.
