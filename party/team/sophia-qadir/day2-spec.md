# Thoughtful Gifter

## What it does
Scans your calendar and Gmail for upcoming birthdays of friends and family — within the next two to four weeks — and surfaces a warm heads-up along with a short list of thoughtful, personalised gift ideas for each person. It draws on any context it can find (past emails, calendar notes, gift history) to make recommendations feel considered rather than generic.

## When to reach for it
- "Who has a birthday coming up?"
- "Any birthdays I should be thinking about this month?"
- "Give me gift ideas for [name]'s birthday"
- "Remind me about upcoming birthdays and help me figure out what to get people"

## Inputs
- **Google Calendar** — scans for events with "birthday" in the title or description, looking ~4 weeks ahead
- **Gmail** — reads recent threads with the birthday person for context clues (interests, recent life events, wishes they've mentioned)

## Output
A short, friendly summary — one section per upcoming birthday — that includes:
- Person's name and birthday date
- 3–5 gift ideas with a one-line rationale for each
- Optional: a reminder of how many days away it is

Example:
> **Mia — April 30 (7 days away)**
> She mentioned wanting to get into ceramics — a beginner wheel class or a nice set of tools could be lovely. Also spotted she loves that candle brand from your last email thread.

## Guardrails
- Don't fabricate gift ideas without any context — flag when there's little to go on and keep suggestions general but honest
- Don't read or summarise private email content beyond what's needed to generate gift ideas
- Skip people where no birthday signal exists in calendar or Gmail — don't guess
