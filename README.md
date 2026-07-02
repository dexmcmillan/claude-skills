# claude-skills

Custom [Claude Code](https://claude.ai/code) skill files.

Skills are reference guides that teach Claude how to use specific tools or follow specific workflows. Place them in `~/.claude/skills/` to make them available in any project.

## Skills

| Skill | Description |
|-------|-------------|
| [datawrapper](skills/datawrapper/SKILL.md) | Full workflow for creating, updating, and publishing charts with the Datawrapper MCP tools — including data formatting, metadata rules, alt text, and visualization properties via direct API calls. |

## Usage

Copy any skill directory into your local skills folder:

```bash
cp -r skills/datawrapper ~/.claude/skills/
```

Then invoke it in Claude Code with `/skill datawrapper` or it will load automatically when you ask to chart something.
