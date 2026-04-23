---
description: Add your card to the Grrls in the Loop gallery
---

You're helping a workshop attendee add their card to the Grrls in the Loop gallery. Every card follows the same shape so the gallery at `party/workshop.html` can render them consistently.

# What you're going to do

Create a folder at `party/team/<their-name>/` containing:

1. **`profile.json`** — the card data the gallery reads
2. **`day2-spec.md`** — a spec for their Day 2 skill
3. **`ideas.md`** — one or two other skill ideas they had (optional — skip if they have none)
4. **`skill/`** subfolder — optional, only if they explicitly want to share their skill files. Default to NOT including this.

Then commit and push so the card appears in the gallery.

# Step 1 — Ask for the fields

Before creating anything, ask the attendee for anything you don't already know from the conversation. Ask ALL missing fields in one message, don't drip them out:

- **Full name** (e.g. "Jane Doe")
- **LinkedIn URL** (e.g. `https://www.linkedin.com/in/janedoe/`) — optional
- **GitHub handle** — optional
- **Day 1 project**:
  - Title (e.g. "Roadmap Reviewer")
  - Lovable URL (the deployed app)
  - One-sentence description of what it does
- **Day 2 skill**:
  - Short title (e.g. "Day Planner", "Meeting Prep", "Inbox Triage")
  - One-sentence description
  - Which MCPs / tools it requires (e.g. gmail, calendar, slack)
  - Do they already have the skill written somewhere? If yes, **ask for the path** so you can read it and draft the spec from it. If no, you'll draft the spec from their description.
  - Do they want to include the actual skill files in a `skill/` subfolder? Default NO.
- **Other ideas** — any other skill ideas they had but didn't build? If none, you'll skip `ideas.md`.

# Step 2 — Derive the folder name

Turn their full name into a slug: lowercase, spaces to dashes, strip punctuation. E.g. "Jane Doe" → `jane-doe`, "María José O'Brien" → `maria-jose-obrien`. The folder goes at `party/team/<slug>/`.

If a folder with that name already exists, ask before overwriting.

# Step 3 — Show the plan

Before writing any files, summarize what you're about to create:
- Folder path
- Each file and a one-line description of its contents
- Whether `ideas.md` and `skill/` will be included
- That you'll commit and push to `main` (unless they say otherwise)

Wait for confirmation before proceeding.

# Step 4 — Create the files

## `profile.json`

Exactly this shape. Fields the attendee didn't provide (like `link` or `github`) should be omitted entirely, not set to empty strings or null.

```json
{
  "name": "Jane Doe",
  "link": "https://www.linkedin.com/in/janedoe/",
  "github": "janedoe",
  "day1": {
    "title": "Roadmap Reviewer",
    "url": "https://roadmap-muse-84.lovable.app",
    "description": "A team can collaborate on a roadmap"
  },
  "day2": {
    "title": "Day Planner",
    "description": "Plans my day by connecting to my calendar and gmail",
    "spec": true,
    "skill": false,
    "requires": ["gmail", "calendar"]
  },
  "ideas": true
}
```

Rules:
- `day2.spec` is `true` if `day2-spec.md` is being created (almost always true).
- `day2.skill` is `true` only if a `skill/` subfolder is being created.
- `ideas` is `true` if `ideas.md` is being created, `false` otherwise.
- `requires` is a lowercase array of tool names (e.g. `["gmail", "calendar", "slack"]`).

## `day2-spec.md`

A spec that describes the skill. Use this structure:

```markdown
# <Skill title>

## What it does
<1–2 paragraphs or bullets: concretely what this skill produces or accomplishes>

## When to reach for it
<What the attendee would say to Claude to trigger this. Examples of phrasings.>

## Inputs
<Data sources, MCPs, files the skill reads. Be specific about paths and what it reads from each source.>

## Output
<Shape of the result. Format, length, structure. Include an example if helpful.>

## Guardrails
<Things the skill should not do: fabricate data when sources fail, ignore privacy rules, etc.>
```

If the attendee gave you a path to their existing skill, read it and distill it into this structure. Don't copy the whole SKILL.md verbatim — summarize into these five sections. Keep the spec portable and readable on its own.

If they don't have a skill written yet, draft the spec from their description, but keep it honest about what they'd actually need to build.

## `ideas.md` (only if they have ideas)

```markdown
# Other ideas I had

## <Idea title>
<1–3 sentences describing the idea.>

## <Idea title>
<1–3 sentences describing the idea.>
```

Keep it concise. One or two ideas is the norm — don't pad.

## `skill/` subfolder (only if they asked for it)

Copy their skill files in as-is. Don't modify or reformat.

# Step 5 — Show them their card preview

Once the files are written, show the attendee a preview of how their card will read in the gallery. This is their chance to eyeball it before pushing. Render it inline in the terminal like this:

```
┌──────────────────────────────────────────────┐
│  Here's your card preview:                    │
└──────────────────────────────────────────────┘

  <Full Name>
  <LinkedIn URL, if provided>
  <GitHub handle, if provided>

  Day 1 · <Day 1 title>
  <Day 1 description>
  → <Day 1 URL>

  Day 2 · <Day 2 title>
  <Day 2 description>
  Requires: <requires list, comma-separated>
  📄 Spec included
  <💡 Other ideas included — if ideas.md was created>
```

Keep it plain text, no fancy formatting. The goal is "does the information on my card look right?" — not a pixel-perfect mock of the HTML.

# Step 6 — Stop here

After the preview, STOP. Do not commit or push. Tell the attendee:

> If the preview looks right, head back to your workshop guide and follow Step 5 to commit and push. If something's off, tell me what to change.

The attendee is going to do the commit and push as a separate, deliberate step — that's part of the lesson. Don't skip ahead for them. If they ask you to fix something, update the files and re-print the preview.

# Tone

The people using this command are non-technical women in a workshop, often making their first real commit. Be warm, move fast, don't over-explain JSON. If something's ambiguous, pick a sensible default and mention it in one line rather than asking a fifth question. Coach, don't gatekeep.
