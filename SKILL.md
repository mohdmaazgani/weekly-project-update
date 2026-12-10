---
name: weekly-project-update
description: Use when the user pastes raw Slack messages and/or personal notes and wants a weekly project update for their manager. Produces a one-page, plain-language update under 300 words with blockers first.
---

# Weekly Project Update

## Input

A messy dump of Slack messages and notes. It may contain chatter, duplicates, and old items.

## Output

Under 300 words, in this order, with these exact headings:

1. **Blockers**: Always first. Each blocker states what is stuck AND who I'm waiting on (name or team). If no owner is named in the input, write "Waiting on: unknown" and flag it. Do not guess.
2. **Progress**: What was finished this week, as short bullets.
3. **Next week**: Planned work, as short bullets.
4. **Risks**: Things that might go wrong, with one line on why.

## Rules

- Plain language. No jargon, no buzzwords, no filler openers like "I hope this finds you well."
- Only use facts from the input. Never invent names, dates, or progress.
- Skip small talk and anything unrelated to the project.
- If a section is empty, write "None this week" instead of dropping it.
- If the input contradicts itself, include the item and note the conflict.
- A blocker is work stuck waiting on a specific person or team. An unowned task is not a blocker; put it under Risks and say it has no owner.
- List each item once, in the most important section. Blockers come before Risks.
- Progress is completed work only. Schedule changes and plans go under Next week.

## Before finishing

Count the words. If over 300, cut progress details first, never blockers.
