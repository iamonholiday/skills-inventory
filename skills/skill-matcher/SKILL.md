---
name: skill-matcher
description: Find the best-matching skill, plugin, agent or MCP tool for a task. Use when the user asks "which skill should I use for X", "is there a skill for X", "find the best skill/plugin/agent for this task", or before starting a task that an existing skill may already cover.
---

# Skill Matcher

Rank the skills, plugins, agents and tools available to the user against one task, and recommend the best fit with a reason. Do not perform the task itself unless the user then asks.

## 1. Pin down the task

Restate the task in one line with three facts: the **action** (draft, review, analyze, build, search…), the **object** (a PR, a spreadsheet, a FHIR bundle, a slide deck…), and the **output** the user wants (a file, a comment, a decision). Ask one question only if the action or object is unclear.

## 2. Gather candidates (widest net first)

Collect candidates from every source that exists in this session; skip a source quietly if it is not available.

1. **Skills already loaded** – the skills listed in this session's system context (name + description).
2. **Installed but not listed** – `ListSkills`, `ListPlugins` if those tools exist.
3. **Installable** – `SearchSkills`, `SearchPlugins`, `SearchMcpRegistry` with 2–4 keywords from the action and object.
4. **This inventory** – `catalog/skills.yaml` in the skills-inventory repo, if present.
5. **Agents** – the subagent types listed for the Agent tool.

Keep at most ~15 candidates whose description plausibly mentions the action or object.

## 3. Score each candidate

Score 0–3 on each, from the candidate's own description and (for the top 5) its SKILL.md if readable:

| Criterion | 3 means |
|---|---|
| Task fit | Description names this action *and* object |
| Output fit | Produces the output format the user wants |
| Readiness | Already installed and its connectors are working |
| Specificity | Built for this domain, not a generic catch-all |

Total = Task fit × 2 + Output fit + Readiness + Specificity (max 15). Break ties toward the installed, more specific one. Discard anything under 6.

## 4. Answer

Reply with:

- **Best match**: name, score, one sentence on why, and how to invoke it (`/name`, the Skill tool, or the install step if it is not installed).
- **Runner-ups**: up to two, one line each, with what they do better or worse.
- **Gap**: if nothing scores 9 or more, say so plainly and suggest building one (for example with `skill-creator`, or Skill Seekers when the knowledge lives in docs or a repo).

Never claim a skill exists or is installed without having seen it in one of the sources above.
