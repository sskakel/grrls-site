# Monday Standup + Performance Review Planner

## What it does

One connected weekly-rhythm → performance-review loop:

- **Every Monday by 12pm ET**, drafts my Slack update for #product-mktg-growth with three sections — Priorities (what I'm focused on this week), Wins (what moved last week), and Flags (decisions, blockers, OOO). Pulls from calendar, Slack activity, daily notes, and active project docs. I review and post it myself.
- **After each draft**, it silently appends that week's Wins to a running wins log, expanding each bullet into a full sentence with enough context to still be useful 6 months later.
- **At review season**, it reads the wins log, my past Culture Amp self-reflections, and Mozilla's Marketing Career Level Guide, then drafts all four self-reflection questions in my voice, mapped to P5 competencies — so I'm editing, not starting from scratch.

## When to reach for it

- "Draft my Monday update" / "write my weekly stand-up" / "weekly Slack message"
- Automatically every Monday morning before 12pm ET
- "Prep my performance review" / "draft my self-reflection" / "it's review season" / "I need to fill out Culture Amp"

## Inputs

- **Google Calendar** (MCP) — last week and this week, Mon–Fri
- **Slack** (MCP) — my DMs and active channels from the past week, scoped to my user via `from:` / `to:` filters. Never reads private or sensitive channels.
- **Local files:**
  - `context/Admin/Daily Notes/YYYY/MM-Month/` — daily notes for the period
  - `context/Projects/` — active project docs and running-findings files
  - `context/Admin/reminders.md` — things I've explicitly flagged to surface
  - `context/Me/wins-log.md` — the running wins log (a sink on Monday, a source at review time)
  - `context/Me/culture amp/` — past self-reflections, for voice calibration
  - `context/Me/Marketing Career Level Guide - Final.pdf` — P5 competency rubric

## Output

**Weekly Monday update:** a single Slack-ready message, plain bullets using •, three sections — Priorities (~5 bullets), Wins (1–3), Flags (1–3). No markdown headers, no bold, no filler phrases. Matches my channel's tone: warm, matter-of-fact, specific. Delivered as a draft in the conversation for me to review and post.

**Performance review:** four clearly labeled sections (Q1–Q4) answering Culture Amp's prompts. First-person narrative in my voice with bold subheadings per initiative, prose paragraphs, and bullets reserved for concrete metrics or shipped outcomes. Behaviors mapped to P5 CLG competencies without overreaching into P6 language.

## Guardrails

- Never posts to Slack on my behalf — always hands me a draft
- Never submits a performance review — I copy/paste into Culture Amp myself
- Never fabricates wins, metrics, or flags when source data is thin — names what's missing instead of guessing
- Never includes content from private or sensitive Slack channels
- Never inflates level language beyond what the evidence supports
- If a data source is unavailable, says so explicitly in the draft rather than filling in blind
