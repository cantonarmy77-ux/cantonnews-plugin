---
name: canton-research
description: Answer questions about the Canton Network from published sources. Use for questions about Canton projects, institutions, validators, CIPs, governance votes, partnerships, people, jobs or how something on Canton works, and when someone wants a claim about Canton checked.
---

# Canton research

**Find the record.** Pick the most direct tool:

| Question about | Start with |
| --- | --- |
| A topic, claim, CIP number or headline | `search_cantonnews` |
| A project or company | `find_canton_projects`, then `get_article` on its `cantonnews_profile` link |
| A vote or proposal | `get_governance_proposals` |
| A term | `explain_canton_term` |
| Jobs, videos, dates | `find_canton_jobs`, `find_canton_media`, `get_upcoming_events` |

**Read before answering.** Search results are pointers. Open the record with `get_article`. If `next_offset` is not null, keep reading until you have the part you need.

**Say exactly what the source supports.**
- A proposal has a stage: voting, approved, implemented, rejected or expired. Report the stage, its date and the evidence given. `approved` means the vote passed, not that the change is live.
- Keep labels: press release, sponsored, republished from a third party. Attribute a republished piece to its original publisher.
- If an article shows a correction or a later update, use the later information.
- A planned date is a plan. Do not report it as something that happened.

**Cite.** Link the CantonNews URL for each claim, with its date. Link the original source too when the record gives one.

**No result means no result.** Say CantonNews has no record of it. Do not present the nearest match as the answer.
