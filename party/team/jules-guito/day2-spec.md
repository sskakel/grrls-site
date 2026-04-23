# Daily briefing

## What it does
A one-screen morning briefing (~30 seconds to read) that catches you up on your day before you open your inbox. It covers: weather with a dressing cue, today's calendar with prep flags on meetings that need them, any evening workout you have scheduled, a small health-supportive cue tied to the shape of the day, 1–3 urgent unreplied messages from the last 12 hours, a "heads up" section for older-but-still-active threads (RSVPs, expiring quotes, approaching deadlines), and one concrete first-thing-to-tackle. Eventual target: an Apple Shortcut triggers the briefing on a schedule and emails it to you every morning before you wake up.

## When to reach for it
"Good morning," "gm," "brief me," "morning briefing" — or anything that signals you want a snapshot of your day before it starts. It's personal and tailored, not a generic day planner.

## Inputs
- **Weather** — web fetch for the user's city, in °F, with current conditions, high/low, and rain chance.
- **Google Calendar (MCP)** — today's events across all calendars, including shared subcalendars. Enumerate with `list_calendars`, then `list_events` per calendar using ISO 8601 `startTime`/`endTime`.
- **Gmail (MCP)** — recent threads, scanned with judgment rather than keywords. "Urgent unreplied" = last 12h. "Heads up" = last ~7d but still time-sensitive today.
- **Local reminders file** — a markdown to-do list used to pick the first-thing-to-tackle.
- **Local schedule preferences file** — optional, describes how the user likes their day structured.

## Output
Plain markdown, under 300 words, always in this order: greeting → weather → Today (calendar) → Evening workout → Body (health cue) → Needs a reply → Heads up *(omit if empty)* → First thing to tackle → signoff. Warm, crisp voice. Short sentences. No hedging, no filler.

## Guardrails
- If a data source errors or isn't connected, show `[section]: unavailable` — don't silently skip, don't fabricate.
- Skip automated senders (CI, marketing, receipts, calendar invites) when scanning for urgent messages. A templated message from a bot domain doesn't count as "needs a reply" even if it sounds urgent.
- Never surface contents from threads or docs marked private.
- Stay within the word budget by trimming words per item, not by cutting sections.
- No meta commentary about the process or the skill itself — the output *is* the briefing.
