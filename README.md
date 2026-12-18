# claude-whats-new

A Claude Code plugin that pulls recent Claude/Anthropic updates and explains what they mean for **your** specific project.

Anthropic ships fast. Changelogs exist — Claude Code even has a built-in `/release-notes` command. But the missing layer is **relevance**: "what does this change mean for *my* workflow, and should I do anything about it?"

This plugin bridges that gap. It reads your project's `CLAUDE.md`, skills, and MCP server configuration, then generates a personalized brief that tells you what matters and what doesn't.

## How it's different from `/release-notes`

| | `/release-notes` (built-in) | `/whats-new` (this plugin) |
|---|---|---|
| Shows changelog | Yes | Yes |
| Tracks what you've already seen | No | Yes |
| Reads your project context | No | Yes |
| Personalized relevance analysis | No | Yes |
| Multiple sources (changelog, blog, CLI) | No — CLI only | Yes |
| Actionable recommendations | No | Yes |

## What it does

Run `/claude-whats-new:whats-new` in any project. The skill:

1. **Fetches** recent updates from three sources:
   - [Claude Changelog](https://claude.com/changelog) (RSS) — releases across every Claude product, including the API and SDKs
   - [Claude Blog](https://claude.com/blog) — best practices and longer launch posts
   - [Claude Code releases](https://github.com/anthropics/claude-code/releases) — version-level CLI/harness changes

2. **Diffs** against what you've already seen (tracks state in `~/.claude-whats-new/last-seen.json`)

3. **Reads your project context** — your `CLAUDE.md`, skills, and MCP server configuration

4. **Generates a personalized brief** explaining:
   - What's new (brief summary per item)
   - What's relevant to *this project* specifically
   - What action to take (if any)

## Example

The same update produces different briefs depending on your project:

**A project using Gmail/Calendar MCP servers:**
> "Managed Agents moved to beta. You use Gmail and Calendar MCP servers with a Chief of Staff agent — this could let you run scheduled triage without your laptop open."
> **Action:** Read the post when scoping headless agent runs.

**A standard dev project:**
> "Managed Agents moved to beta. Useful for long-running CI/CD tasks or background code generation."
> **Action:** No immediate action needed.

## Install

```
/plugin marketplace add musses/claude-whats-new
/plugin install claude-whats-new@claude-whats-new
```

## Usage

```
/claude-whats-new:whats-new
```

Run it whenever you want to catch up. First run shows the last 2 weeks of updates.

## Requirements

- [Claude Code](https://claude.ai/code)
- `gh` CLI ([GitHub CLI](https://cli.github.com/)) — authenticated, for fetching release data
- Internet access (for the changelog feed and blog)

## How personalization works

The skill reads your project's:
- **CLAUDE.md** — your project identity, tools, workflows, and rules
- **Skills** — what slash commands you have installed
- **MCP servers** — what integrations are configured (Gmail, Calendar, Linear, etc.)

No project context is sent anywhere external. Claude reads it locally during skill execution and uses it to filter and contextualize the update brief.

## State

Update tracking is stored in `~/.claude-whats-new/last-seen.json` (your home directory, not the project). It records the last-seen date/version per source so subsequent runs only show new items.

Delete this file to reset and see the last 2 weeks again.

## Contributing

Issues and PRs welcome. This is a simple plugin — the core logic lives entirely in `skills/whats-new/SKILL.md`.

## License

MIT
