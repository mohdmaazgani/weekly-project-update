# Weekly Project Update Skill

Turns a messy dump of Slack messages and notes into a one-page weekly update for your manager. Blockers come first, each with the person you're waiting on. Under 300 words, plain language.

## How to use

1. Add `SKILL.md` to your AI tool as a skill (Claude Code, ChatGPT, or Codex), or paste its text into a chat.
2. Paste your Slack messages and notes.
3. Get a short update with: Blockers, Progress, Next week, Risks.

## Example

**Input**

```
[Mon 9:14] Dana: backend API for the invoice export is done, merged to main
[Mon 9:20] me: still waiting on Raj for the staging credentials
[Tue 14:30] me: lol who ordered the pizza
[Wed 16:40] Tom: client asked if we can add CSV export too, not sure on timeline
my notes: next week start dashboard build. Vendor contract renewal due end of month, no one has started it.
```

**Output**

```
Blockers
- Invoice export testing is stuck. Waiting on: Raj (staging credentials).

Progress
- Invoice export backend is finished and merged to main (Dana).

Next week
- Start the dashboard build.
- Finish invoice export testing once Raj sends the credentials.

Risks
- Vendor contract renewal is due end of month and has no owner, so it could lapse.
- Client asked for CSV export too. Timeline is unknown (Tom), so it could add unplanned work.
```

## What I changed after testing

- Unowned tasks now go under Risks, not Blockers.
- Each item is listed once, so nothing repeats across sections.
- Progress is completed work only.
- Days are left out unless a deadline matters.
- Blockers say how long they've been stuck, when the input says.

## Contributing

Found a slip or have an idea? Open an Issue. To fix it yourself, fork the repo, edit `SKILL.md`, and open a pull request with the input that shows the problem.
