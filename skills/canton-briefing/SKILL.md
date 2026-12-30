---
name: canton-briefing
description: Write a dated, sourced briefing on the Canton Network. Use when someone asks what is new, what happened today or this week, or wants a recap or digest about Canton, Canton Coin (CC) or its ecosystem.
---

# Canton briefing

1. Call `get_canton_briefing`. If `complete` is false, note which parts are listed in `unavailable`.
2. For a period longer than a day, call `get_latest_news` with `days` set to that period. Add `get_governance_proposals` and `get_upcoming_events` when votes or dates matter to the request.
3. Read the two to four stories that matter most with `get_article` before describing them. Headlines alone are not enough to state what changed.
4. Write the briefing:
   - Open with the one development that matters most, and why.
   - Follow with the other stories, one or two sentences each, with the date and a link.
   - Add market or network figures only if they are current. Give each one its observation time.
   - Close with what is coming up. If an event has no confirmed time, give the date and say the time is not confirmed.

Leave a section out if there is nothing in it. Name any part of the data that was unavailable instead of filling the gap.
