# Telebiz Skills

A collection of [Claude Code Skills](https://code.claude.com/docs/en/skills) for [Telebiz](https://telebiz.io) - the AI-powered Telegram CRM.

These skills extend your Telebiz agent with conference networking workflows: finding attendees across your Telegram groups and automating post-event follow-ups.

## Skills Included

| Skill | Description |
|-------|-------------|
| [conference-attendee-finder](skills/conference-attendee-finder/) | Search your Telegram groups to find people attending a specific conference |
| [conference-follow-up](skills/conference-follow-up/) | Automatically follow up with contacts you met at a conference |

## Installation

### Option 1: Clone as a plugin (recommended)

Clone this repo and add it as an additional directory in Claude Code:

```bash
git clone https://github.com/USER/telebiz-skills.git ~/.claude/plugins/telebiz-skills
```

Claude Code automatically discovers skills from plugin directories.

### Option 2: Copy individual skills

Copy any skill folder into your personal or project skills directory:

```bash
# Personal (available across all projects)
cp -r skills/conference-attendee-finder ~/.claude/skills/

# Project-specific
cp -r skills/conference-attendee-finder .claude/skills/
```

### Option 3: Use with Telebiz MCP directly

If you're using the Telebiz MCP server, you can register these as Telebiz skills using the `createSkill` tool. See each skill's README for the Telebiz-specific setup.

## Requirements

- [Claude Code](https://claude.com/claude-code) CLI
- [Telebiz](https://telebiz.io) account with MCP server connected
- Telegram account linked to Telebiz

## Usage

Once installed, Claude will automatically detect when to use these skills based on your requests. You can also invoke them directly:

```
/conference-attendee-finder ETH Denver 2026
/conference-follow-up
```

## How It Works

These skills leverage Telebiz MCP tools to:

1. **Search messages** across your Telegram groups for conference-related keywords
2. **Collect contact data** (names, handles, projects) from matched conversations
3. **Generate structured output** with attendee lists
4. **Send follow-up messages** with rate limiting and user confirmation

All actions respect Telegram rate limits and require user approval before sending any messages.

## Contributing

Have a Telebiz skill to share? PRs welcome! Follow the [Claude Code Skills format](https://code.claude.com/docs/en/skills):

1. Create a folder under `skills/` with your skill name
2. Add a `SKILL.md` with YAML frontmatter (`name`, `description`) and markdown instructions
3. Optionally add supporting files (templates, scripts, examples)
4. Add a README.md to your skill folder explaining usage

## License

MIT
