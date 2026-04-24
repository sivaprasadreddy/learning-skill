# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This is a **Claude Code skill** project. It defines installable skills that extend Claude Code's capabilities. There are no build tools, package managers, or test runners — the "source" is Markdown files that Claude Code reads at runtime.

## Skill Structure

```
skills/
  <skill-name>/
    SKILL.md          # Required: skill metadata (frontmatter) + behavioral instructions
    references/       # Optional: auxiliary reference docs the skill reads at runtime
      *.md
```

The `SKILL.md` frontmatter fields:
- `name` — must match the directory name
- `description` — used by Claude to decide when to auto-trigger the skill

## Current Skill: `tech-learning-guide`

Generates a structured 8-section learning guide for any technical topic. Triggered by phrases like "teach me X", "roadmap for X", "how do I learn X".

The skill reads two reference files at runtime to calibrate output:
- `references/concept-tiers.md` — how to classify concepts into Basics / Foundational / Advanced by technology category
- `references/schedule-templates.md` — how many weeks to allocate per technology type (languages: 8–10 wks, frameworks: 6–8 wks, protocols: 4–5 wks, single libraries: 2–3 wks)

## Authoring Guidelines

When editing `SKILL.md`:
- The frontmatter `description` field controls when Claude auto-triggers this skill — make it specific enough to avoid false positives, broad enough to catch natural phrasings
- Reference file paths in `SKILL.md` are relative to the skill directory; Claude reads them verbatim, so keep them terse and well-structured
- The output format described in `SKILL.md` is prescriptive — Claude follows it as a template, so section order and structure matter
- Quality guidelines near the bottom of `SKILL.md` are guardrails, not suggestions — Claude treats them as constraints
