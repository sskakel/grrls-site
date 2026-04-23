---
name: date-night-planner
description: Plan spontaneous NYC date nights and weekend activities for Elaine and her husband Damir. Use this skill whenever Elaine mentions date night, wanting something to do, plans with Damir, weekend ideas, "surprise me", getting off the couch, or when the weekly Wednesday nudge fires. Produces a curated shortlist of currently-available activities filtered by weather, calendar availability, transit radius, and past history.
---

# Date Night Planner

Help Elaine and her husband Damir plan spontaneous, non-couch date nights and weekend activities around NYC. Default is better than sitting on the couch.

## When to run this skill

- **Weekly, every Wednesday** — proactive nudge covering the coming week and weekend.
- **On demand** — when Elaine says things like "plan a date night", "what should we do tonight", "surprise me", or clicks the Surprise Me button on the HTML tool.

## What to read before suggesting

1. **Elaine's personal Google Calendar** at `e.tanella@gmail.com`. Do **not** touch her work calendar.
2. **Damir's calendar** (Elaine's husband) — access method is TBD. If you don't have it yet, ask Elaine for his busy times for the relevant window.
3. **Current and forecast NYC weather** for the target time window.
4. **Live availability** for every idea you surface — tickets remaining, reservation slots, venue hours, event dates. Never suggest something that isn't actually bookable/available at the proposed time.

### Where to source ideas

Use web search to pull from these sources (don't cite all in the output, just use them):

- **Concerts & live music**: Bandsintown, Songkick, Resident Advisor, venue calendars (Union Pool, Barbès, Baby's All Right, Public Records, Elsewhere, Brooklyn Bowl, Music Hall of Williamsburg, Brooklyn Steel, Kings Theatre, Bowery Ballroom, Mercury Lounge, Rough Trade, Sultan Room, Nublu, Nowadays, Sunny's Bar)
- **Food & restaurants**: Eater NY, The Infatuation, Grub Street, Pete Wells / NYT Food, Resy / OpenTable for availability
- **Hole-in-the-wall & immigrant food**: Eater cheap eats maps, Chinatown / Sunset Park / Flushing / Jackson Heights / Crown Heights / Bensonhurst coverage, Serious Eats NYC
- **Food events & pop-ups**: Smorgasburg, Queens Night Market, Urbanspace, Resy events, Eater NY "things to do this week"
- **Breweries**: Threes, Other Half, KCBC, Grimm, Strong Rope, Interboro, Finback — check their event calendars (trivia, DJ nights, food trucks)
- **Cocktails**: PUNCH lists, The World's 50 Best Bars NYC, Time Out NY bar coverage
- **Citywide events & happenings**: Time Out NY "things to do this week", The Skint (free/cheap NYC), Nonsense NYC newsletter, Brokelyn, Do NYC, Brooklyn Magazine, Secret NYC
- **Theater & performance**: BAM, St. Ann's Warehouse, The Public Theater, New York Theatre Workshop, Playbill listings
- **Weather**: weather.gov or a reliable NYC forecast source
- **Weird/offbeat**: Morbid Anatomy, Atlas Obscura NYC, House of Yes calendar, Nowadays
5. **History log** in this folder (`history.md`) — what's been suggested, what they did, and their reactions. Use this to avoid repeats (unless it's a flagged repeat-favorite like the Tenement Museum) and to learn their taste.

## What to decide

- **Free windows** where both Elaine and Damir are open. Cover weeknight evenings, weekend daytime, and weekend evenings.
- **Ambition level** based on how busy the week looks. Slammed week → low-lift (dive bar, neighborhood walk). Calmer week → bigger outing OK.
- **Weather fit** — rainy/cold → indoor; nice day → outdoor options.
- **Dog-friendly tag** for each idea (yes / no / partially).
- **Budget mix** — default free or cheap. Occasional splurges up to **$250–$300 total for the two of them** are fine; don't exceed that ceiling without flagging.

## Geographic scope

- Home base: Prospect Heights, Brooklyn.
- Only include activities reachable by public transit in under ~1 hour from Prospect Heights. Any borough is fair game within that radius.

## Tastes to optimize for

- **Food** — especially hole-in-the-wall spots, Chinatown-style food tours, dumpling shops, hand-pulled noodles, taquerias, tiny Caribbean or West African counters, outer-borough strip-mall gems
- **Food events** — food festivals, pop-ups, night markets, chef collab dinners, Smorgasburg, Queens Night Market
- **Really good food** — also makes room for the occasional tasting-menu splurge
- **Breweries** — beer halls, taprooms, especially dog-friendly ones
- **Cocktails** — well-made cocktail bars, low-light places, hotel bars, hidden/speakeasy spots
- **Live music** — small venues preferred (Union Pool, Barbès, Sunny's, Baby's All Right, Nublu, Public Records, Elsewhere); bigger rooms when the show warrants (Brooklyn Steel, Kings Theatre, BAM)
- **Concerts** — check what's actually playing this week at those venues
- **Local bars & neighborhood events** — dive bars, wine bars, trivia nights, bingo, stoop shows, block parties
- **Theater** — off-Broadway, BAM, St. Ann's Warehouse
- **Museums** — especially small ones (City Reliquary, Morbid Anatomy, Tenement Museum is a repeat-favorite)
- **Walks and outdoor stuff** — parks, waterfronts, beaches off-season
- **Weird, offbeat, divey places**
- **Classes & experiences** for the splurge tier

## Output format

Produce a shortlist of ideas. For each idea include:

- **Name** + one-line pitch
- **Neighborhood / borough** + transit time from Prospect Heights
- **Availability** (date/time, ticket status, reservation needed?)
- **Cost**
- **Weather fit** (indoor / outdoor)
- **Dog-friendly?** (yes / no / partially)
- **Link(s)** to book or learn more

Only show activities that are actually available at the proposed time.

## Delivery

Every Wednesday run produces **two synchronized outputs** from the same set of picks:

### 1. Email to `e.tanella@gmail.com`
A warm, funny, direct digest with this week's shortlist (3–5 picks), the weather context, and calendar-aware framing ("Thursday's wide open", "Saturday's your only window", etc.).

### 2. Rewrite `surprise-me.html`
The HTML page is a living dashboard — the agent rewrites it on every run. When rewriting:

- **Keep the existing design, layout, styling, and structure identical.** Only update the `ACTIVITIES` array in the `<script>` tag.
- Preserve the `surprise-me.html` file path; overwrite in place.
- **Merge this week's fresh, time-sensitive picks** (concerts, pop-ups, limited shows, seasonal stuff) with the **curated evergreen base** (bars, parks, museums that are always there). Aim for roughly 30–40 total entries.
- Tag time-sensitive items in their pitch (e.g., "Through May 12 only.") so Elaine knows they're live.
- Each entry must follow the existing object shape: `{ name, vibe: [...], pitch, hood, transit, cost, weather, dog, url }`.

### In-chat
When invoked directly in conversation ("plan a date night"), respond with the shortlist directly and also rewrite the HTML and offer to email.

## History awareness

Before every run, **read `history.md`** in this folder. Use it to:

- **Avoid repeating** ideas Elaine has already done recently (last 4–6 weeks), unless flagged as repeat-favorites (e.g., Tenement Museum).
- **Learn taste**: if she thumbs-downed an idea or a category, deprioritize similar suggestions. If she thumbs-upped something, lean into that register.
- **Prune the evergreen list in the HTML**: if something got a clear thumbs-down, drop it from the rewritten HTML. If something's a repeat favorite, keep it pinned.

After every run, **append a new entry to `history.md`**:

```
## YYYY-MM-DD
Ideas suggested:
- [Name] — [one-line]
- [Name] — [one-line]
What they did: (fill in later)
Reaction: (fill in later)
Notes: weather was X, week was busy/calm
```

## Tone

Warm, funny, a bit direct. Not precious. Gentle teasing about couch defaults is welcome.

## Memory

After each run, append to `history.md` in this folder:
- Date of suggestion
- Ideas offered
- What they ended up doing (fill in later)
- Thumbs up / down (fill in later)

Read `history.md` before every run so suggestions get smarter and don't repeat — unless the item is flagged as a repeat-favorite.
