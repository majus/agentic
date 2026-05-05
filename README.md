# Agentic Skills

A collection of reusable skills for AI coding agents, following the [Agent Skills specification](https://github.com/vercel-labs/skills).

Skills are portable instruction packages that an agent loads on demand. Each skill teaches the agent _when_ to act and _what_ to do — without bloating the base prompt.

## Layout

```
skills/
  <skill-name>/
    SKILL.md
```

The Vercel CLI also recognizes `skills/.curated/`, `skills/.experimental/`, and `skills/.system/` for staging skills at different maturity levels. Add those subdirectories as the collection grows.

## SKILL.md format

Every skill is a directory containing a `SKILL.md` file with YAML frontmatter and a markdown body.

```markdown
---
name: my-skill
description: One-line summary of what the skill does and when to use it
---

# My Skill

## When to use

Trigger conditions — what the user is asking, what files are involved, what signals indicate this skill applies.

## Steps

1. First action.
2. Second action.
3. Third action.

## Examples

Concrete before/after or input/output examples.
```

### Frontmatter fields

| Field                | Required | Notes |
|----------------------|----------|-------|
| `name`               | yes      | Lowercase, hyphen-separated. Must match the directory name. |
| `description`        | yes      | One sentence. The agent reads this to decide whether to load the skill. |
| `metadata.internal`  | no       | Set `true` to hide from default discovery. Surfaced only when `INSTALL_INTERNAL_SKILLS=1`. |

### Authoring guidance

- **Be specific about triggers.** A skill is only useful if the agent can decide _when_ to apply it.
- **Lead with action, not background.** The body is read mid-task; the agent needs steps, not philosophy.
- **One skill, one job.** Split overlapping skills rather than nesting concerns.
- **Keep it under ~200 lines.** Skills are loaded into context — large files crowd out the actual work.

## Available skills

_None yet._ Add a skill when you notice an agent behavior you want to standardize, then list it here.

## Installing into an agent

Skills in this repo work with any agent that follows the Agent Skills spec. The simplest path is to symlink or copy the relevant `<skill>/` directory into the agent's skills directory — for example:

- Claude Code: `~/.claude/skills/<skill>/`
- Project-scoped: `.claude/skills/<skill>/` (or `.agents/skills/<skill>/`)

The Vercel `skills` CLI can also install directly from a repo URL.

## Contributing a skill

1. Create `skills/<skill-name>/SKILL.md`.
2. Fill in the frontmatter (`name`, `description`).
3. Write the body: _When to use_, _Steps_, _Examples_.
4. Add a row to the table above.
