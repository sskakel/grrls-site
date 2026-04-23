# Comp Title Finder

## What it does
Finds comparable ("comp") novels for use in query letters to literary agents. Takes a writer's own manuscript sample and current query letter as input, then surfaces 10+ recently published novels that share tone, voice, theme, or audience — each with a full positioning paragraph explaining *why* it's a useful comp and how the writer's book sits next to it.

The output is ready to paste into a query letter or agent research doc; it's not a raw list of titles.

## When to reach for it
Natural-sounding triggers from the writer:
- "Help me find comps for my novel"
- "What books should I compare mine to?"
- "What are some similar recent novels for my book?"
- Anything that combines the writer's novel with agent querying or positioning.

## Inputs
- The writer's manuscript sample — typically the first few chapters — as a file.
- The writer's current query letter, as a file.
- Web search, to surface novels published in the trailing ~3 years (recency matters for agents).

## Output
Delivered inline in chat, not as a file. A numbered list of 10+ comp novels, each entry including:
- Title and author
- Publication year (must be within the last ~3 years)
- A positioning paragraph: what it shares with the writer's book (voice, structure, theme, audience) and how the writer's book is distinct.

## Guardrails
- Do not invent titles, authors, or publication dates. If web search can't confirm a book exists and was published in the right window, drop it.
- Prefer traditionally-published literary fiction unless the writer's book is genre — match the lane.
- Don't pad the list with famous classics or books older than ~3 years; agents read recency as market awareness.
- Don't rewrite the writer's query letter or manuscript — this skill positions, it doesn't edit.
