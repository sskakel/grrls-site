# Agent Architect

## What it does
Helps Claude design and scaffold new skills (and sub-agents) from a rough idea. Walks through the shape of the skill — what triggers it, what it reads, what it produces, where it should live — and writes a clean `SKILL.md` plus any supporting files. Think of it as a meta-skill: an agent that helps my agent build more agents.

## When to reach for it
- "I want a skill that does X — help me spec it out"
- "Turn this half-written idea into a real skill"
- "Build me a sub-agent for Y"
- "Review this skill and tell me what's missing"

## Inputs
- The rough description of what the new skill should do
- Any existing skills in `.claude/skills/` or `~/.claude/skills/` — read them to match conventions
- Any existing commands in `.claude/commands/` — same reason
- The current project structure, so the new skill knows what files/paths it can assume

## Output
A new folder under `.claude/skills/<skill-name>/` containing:
- `SKILL.md` with frontmatter (`name`, `description`, trigger guidance) and the skill body
- Any helper files the skill needs (templates, example inputs, etc.)
- A short note back to the user explaining what was created and how to invoke it

The `SKILL.md` description should be specific enough that Claude knows when to fire it and when to skip — no vague "helps with tasks" phrasing.

## Guardrails
- Don't invent MCPs or tools that aren't available — check what the user actually has connected before writing `requires`
- Don't overwrite an existing skill without asking
- Keep the skill scoped: one skill, one job. If the idea is really two skills, say so
- Don't pad the `SKILL.md` with fluff — skill descriptions compete for Claude's attention, so every line should earn its place
