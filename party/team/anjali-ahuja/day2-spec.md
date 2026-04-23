# Day Planner

## What it does

Produces a one-screen morning briefing — a markdown summary under 300 words that covers:

- **Weather** for wherever I actually am today (checks calendar for travel; defaults to Boston)
- **Today's calendar** in chronological order, with prep notes for meetings that warrant them (1:1s I don't meet weekly, interviews, external meetings, reviews). Always addresses movement — surfaces a scheduled workout, or suggests one based on gaps and weather if nothing is on the calendar.
- **Needs a reply** — urgent unreplied emails from the last 12 hours, filtered to VIP senders, job-search threads (recruiters, hiring managers, interview scheduling), and LinkedIn InMail notifications. Max 5.
- **Morning note** — two or three sentences, warm and grounded, loosely anchored to the day. Not cheesy, no quotes, no "you've got this."

## When to reach for it

Any morning kickoff request: "brief me", "what's my day look like", "morning rundown", "catch me up", or anything framed around "what do I need to know this morning." Triggers even without the word "briefing."

## Inputs

- **Calendar** — today's events + lookahead for travel context (via calendar MCP)
- **Gmail** — inbox from the last 12 hours, filtered to messages addressed to me where the last reply isn't mine (via gmail MCP)
- **VIP list** — read fresh each run from `~/Desktop/context/Me/vip-senders.md`. Source of truth I edit directly.
- **Preferences** — workout preferences from `~/Desktop/context/Me/about.md` (currently yoga, running, walking)
- **Weather** — web search for the city matching today's location

## Output

A single markdown block with these exact headings, in this exact order, every time — even if a section is "nothing flagged":

```
## Weather — [city]
## Today
## Needs a reply
## Morning note
```

Under 300 words total. No greeting, no signoff, no HTML. Times in local format (9:30 AM). Bullets over prose where it saves space.

## Guardrails

- **Never fabricate.** If a data source fails, say so in the relevant section ("Calendar unavailable", "Gmail unavailable", etc.). A partial briefing is useful; a made-up one isn't.
- **Workout bullet is required.** "Nothing scheduled" alone is a fail — either surface a scheduled workout or offer one concrete suggestion.
- **Banned phrases in the morning note:** "you've got this", "crush it", "make it count." These are the failure mode.
- **Work inbox only.** Skip anything flagged private/confidential.

## Why this shape

Every section maps to a decision I'd otherwise make by switching apps: weather → what to wear, calendar → where to be and with what prep, email triage → what can't wait, morning note → a beat of intention before the day picks me up.
