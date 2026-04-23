# Sunday Meeting

## What it does
Reviews both partners' calendars and gmail for the coming week to understand what's already committed. From there, it proposes a shared plan — who's handling school drop-off, pickups, activities, meals, and any other recurring responsibilities — and writes the agreed blocks directly to the calendar so nothing lives only in someone's head.

The goal is to make the Sunday planning conversation faster and fairer: less "wait, whose week is worse?" and more "here's a draft, let's tweak it."

## When to reach for it
- "Sunday meeting"
- "Plan our week"
- "Let's do the weekly planning"
- "Who's doing what this week?"

## Inputs
- **Calendar** — reads both partners' events for the upcoming week to see what's already booked
- **Gmail** — scans for school newsletters, activity confirmations, appointment reminders, or anything else that affects the schedule

## Output
A proposed weekly assignment grid covering the key recurring roles (e.g. morning drop-off, afternoon pickup, dinner, activities). Each day shows who has what, with notes on conflicts or days that need extra coverage. Once confirmed, the skill writes the agreed blocks to the shared calendar.

Example output shape:
- Monday: Ashley — drop-off / Mike — pickup / Dinner: Ashley
- Tuesday: Mike — drop-off / Ashley — pickup / Activity: soccer (Mike)
- ...

## Guardrails
- Does not make assumptions about who "should" take a task — surfaces conflicts and asks rather than deciding
- Does not send emails or messages to either partner — only reads and writes calendar
- If calendar data is unavailable, surfaces the gap rather than guessing at the week
