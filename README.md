# skills-inventory

Inventory and provisioning of agentic capabilities: agents, skills, tools and workflows.

## Layout

- `skills/` – Claude skills maintained here. Each folder holds a `SKILL.md`.
- `catalog/skills.yaml` – what we know about each capability, whether it is installed, and when to use it.

## Skills

| Skill | Use it to |
|---|---|
| [skill-matcher](skills/skill-matcher/SKILL.md) | Find the best existing skill, plugin, agent or MCP tool for a task |

## Install a skill from this repo

Claude Code (personal): copy the folder into `~/.claude/skills/`, e.g.

```bash
cp -r skills/skill-matcher ~/.claude/skills/
```

Claude.ai / desktop: zip the skill folder and upload it under Settings → Capabilities → Skills.
