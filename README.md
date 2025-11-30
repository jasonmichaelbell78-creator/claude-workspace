# Claude Workspace Template

A generic template repository for setting up a Claude Code workspace with custom commands, agents, and settings.

## What's Included

### Configuration Files

- **`.claude/settings.json`** - Team-shared workspace settings
- **`.claude/settings.local.json`** - Personal/local settings (git-ignored)
- **`.claude/.gitignore`** - Ensures local settings stay out of version control

### Custom Slash Commands

Located in `.claude/commands/`:

- **`/init`** - Generate/update CLAUDE.md documentation for the codebase
- **`/security-review`** - Perform comprehensive security audit
- **`/test`** - Run project test suites
- **`/deploy`** - Deploy with pre-deployment safety checks
- **`/feature <name>`** - Plan and implement new features

### Agent Directory

The `.claude/agents/` directory is available for creating project-specific custom agents.

## Usage

### Option 1: Copy to Your Project

1. Copy the `.claude` directory to your project root
2. Customize `settings.json` for your team's needs
3. Modify or add commands in `.claude/commands/`
4. Create custom agents in `.claude/agents/` if needed
5. Commit `.claude/` to your repository (except `settings.local.json`)

### Option 2: Use as Template

1. Use this repository as a GitHub template when creating new projects
2. Customize the workspace files for your specific project

### Option 3: Clone and Adapt

```bash
git clone <this-repo-url>
cp -r .claude /path/to/your/project/
```

## Customization

### Settings

Edit `.claude/settings.json` to:
- Configure tool permissions
- Set environment variables
- Add project-specific notes or metadata

Edit `.claude/settings.local.json` for:
- Personal model preferences
- Local-only overrides

### Commands

Commands are markdown files in `.claude/commands/`. Each command should have:

```markdown
---
description: Brief description of what this command does
argument-hint: [optional-argument]
---

Detailed instructions for Claude on what to do when this command is invoked...
```

### Agents

Create custom agents in `.claude/agents/` to provide specialized expertise for your project's tech stack.

## Best Practices

**Version Control:**
- ✅ Commit `settings.json` and custom commands
- ❌ Don't commit `settings.local.json` (it's in `.gitignore`)

**Team Settings:**
- Use `settings.json` for team-wide configurations
- Use `settings.local.json` for personal preferences

**Documentation:**
- Use `/init` command to generate `CLAUDE.md`
- Keep `CLAUDE.md` updated as your project evolves

**Security:**
- Run `/security-review` before deployments
- Never hardcode secrets in settings files

## Resources

- [Claude Code Documentation](https://docs.anthropic.com/claude/docs)
- [Settings Schema](https://json.schemastore.org/claude-code-settings.json)
- [Custom Commands Guide](https://docs.anthropic.com/claude/docs/custom-commands)

## License

MIT - Feel free to use and modify for your projects
