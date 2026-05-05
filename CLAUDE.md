# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A content-only library of reusable skills for AI coding agents, following the [Agent Skills specification](https://github.com/vercel-labs/skills) used by Vercel, Claude Code, Cursor, OpenCode, and 50+ other agents. There is no application code, no build, no test runner, and no linter. Tasks here are almost always: write a new `SKILL.md`, edit an existing one, or restructure the skills index.

Read `README.md` for the user-facing spec summary; this file covers conventions that go beyond it.

## Skill structure conventions

Every existing skill in `skills/<name>/SKILL.md` follows this body structure, and new skills should match it:

1. `# Title`
2. One-paragraph framing of the skill's mental model.
3. `## When to use` — concrete triggers (user phrasings, file signals). Include a "do not use this skill when…" clause if there's a near-neighbor skill it could be confused with.
4. `## Steps` — numbered, imperative, action-first.
5. `## Examples` and/or `## Anti-patterns` — at least one of these. Anti-patterns matter as much as steps; they prevent the common failure modes.

Keep each `SKILL.md` under ~200 lines. Skills are loaded into the agent's context window — long skills crowd out the actual work.

## Naming invariant

The frontmatter `name` field, the skill directory name, and the link target in `README.md`'s "Available skills" table **must all match**. When renaming a skill, update all three plus any cross-references in other skills.

## When adding or removing a skill

The "Available skills" table in `README.md` is hand-maintained — there is no script to regenerate it. Add or remove the row in the same change that adds or removes the skill directory.

## Spec compliance

`name` and `description` are the only required frontmatter fields. `metadata.internal: true` hides a skill from default discovery (loaded only when `INSTALL_INTERNAL_SKILLS=1`) and is the right choice for work-in-progress skills you want to commit but not advertise.

The spec also recognizes `skills/.curated/`, `skills/.experimental/`, and `skills/.system/` as maturity tiers. This repo doesn't use them yet — if a skill belongs in one, create the subdirectory rather than tagging the skill some other way.
