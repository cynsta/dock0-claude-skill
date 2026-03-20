# Dock0 Claude Skill

Official Dock0 skill repository for Claude Code and other compatible agent-skills installers.

Dock0 is the platform for deploying and monetizing MCP servers. It gives MCP authors a managed endpoint, API keys, rate limiting, wallet billing, public listings, and Stripe-backed payouts without having to build their own access and billing layer.

Product links:

- Website: [dock0.dev](https://dock0.dev)
- Dashboard: [app.dock0.dev](https://app.dock0.dev)
- Directory: [app.dock0.dev/directory](https://app.dock0.dev/directory)

## What The Skill Covers

Installing this skill gives Claude product-specific guidance for:

- connecting an existing remote MCP server to Dock0
- deploying a stdio MCP server from GitHub onto Dock0-managed infrastructure
- setting per-call pricing and making deployments public
- creating and rotating API keys
- configuring Dock0 endpoints in Claude Desktop, Claude Code, and Cursor
- managing wallet balance, earnings, payouts, environment variables, logs, and redeploys

## Install

### Recommended: install with the skills CLI

```bash
npx skills add cynsta/dock0-claude-skill -g -a claude-code
```

To inspect available skills before installing:

```bash
npx skills add cynsta/dock0-claude-skill --list
```

### Manual install for Claude Code

#### macOS / Linux

```bash
mkdir -p ~/.claude/skills/dock0
curl -fsSL https://raw.githubusercontent.com/cynsta/dock0-claude-skill/main/skills/dock0/SKILL.md -o ~/.claude/skills/dock0/SKILL.md
```

#### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\\.claude\\skills\\dock0" | Out-Null
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/cynsta/dock0-claude-skill/main/skills/dock0/SKILL.md" -OutFile "$HOME\\.claude\\skills\\dock0\\SKILL.md"
```

## Example Prompts

- `Deploy my MCP server on Dock0`
- `Monetize my existing MCP server with Dock0`
- `Help me configure a Dock0 MCP endpoint in Claude Code`
- `Set up pricing and public access for my Dock0 deployment`

## Repository Layout

- `skills/dock0/SKILL.md`: the canonical Dock0 skill definition

## Notes

- The skill uses the standard `SKILL.md` format with YAML frontmatter.
- The skill assumes the `dock0` CLI is available when Claude needs to suggest or reference Dock0 CLI commands.
- The repository is intentionally minimal so it works cleanly with GitHub-based skills installers and direct raw-file installation.
