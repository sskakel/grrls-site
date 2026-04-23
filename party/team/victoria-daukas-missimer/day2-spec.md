# Thank You Note Drafter

## What it does
Drafts personalized thank-you notes in Victoria's voice after interviews, networking calls, and workshops — so she has a real draft to react to instead of staring at a blank message. Adapts the structure and register based on the context: longer and business-grounded for interviews, shorter and warmer for networking, thinking-shift centered for workshops.

The skill prioritizes specificity grounded in what was actually said. It briefly interviews Victoria for the details that make a note land (who she met, 2–3 specific things they discussed, what's next in the relationship) before drafting.

## When to reach for it
After any interview, networking conversation, or workshop where a follow-up note is the next step. Trigger phrasings include:
- "Help me write a thank-you note to [name]"
- "I just finished an interview / networking call — can you draft a follow-up?"
- "Post-interview note for [company]"
- "Thank-you email after my call with [name]"

## Inputs
- **Calendar (MCP):** to find who Victoria met with, when, and the meeting context.
- **Gmail (MCP):** to pull conversation threads, prior emails, and any context about how the meeting came about (warm intro, recruiter, cold outreach).
- **Conversation with Victoria:** for the specifics — what stuck with her, what advice was given, what the next step in the relationship is, any personal connection points.

## Output
A complete email-ready draft (with subject line if requested) in Victoria's voice, structured by context type:
- **Interview:** 4 paragraphs, ~150–220 words. Open wide → excitement grounded in business specifics → echo their advice → close with next step + warmth. Signs `Victoria`.
- **Networking:** 3–4 short paragraphs, ~70–130 words. Warm open → act on something they mentioned → low-pressure forward close. Signs `Thanks again, / Victoria`.
- **Workshop:** 3–4 paragraphs, ~100–150 words. Centered on the thinking-shift the session produced.

Voice rules baked in: opens with "Thank you very much for [X] [time]", em-dashes used sparingly, no semicolons, no corporate filler ("circle back", "touch base"), exclamation points only on warm casual beats.

## Guardrails
- Never invent advice, stories, or details that weren't actually shared. If Victoria didn't give material for a paragraph (like the advice beat), skip it rather than fabricate it.
- Don't draft from thin context — always interview briefly first for the 2–3 specifics that make the note land.
- Don't pivot the tone toward gushing or over-flattery. Warm is the ceiling.
- Don't add a "looking forward to hearing back" pressure beat when the next step is "waiting to hear" — reinforce excitement without nudging.
- Respect the signature opener exactly: `Thank you very much for` — never swap "very much" for "so much" or drop it.
