# From Backlog to One Front Door

**Client:** in-house brand and design team at a growing company (name withheld)
**Role:** Brand Program Manager (contract), Aug 2026 to now
**Stack:** Notion, Slack, Claude agents
**Deck:** [PDF](../assets/pdf/From_Backlog_to_One_Front_Door.pdf)

## The problem

Design requests came from everywhere: Slack DMs, comments, meetings, a Linear board only part of the company used. A request took about 10 days end to end, but someone worked on it for only about 2. The bottleneck was the wait, not the designers.

## What I did

1. **Audited six months of tickets** to find where requests came from, what was always missing and where work stalled.
2. **Designed one front door:** a pinned Slack button that opens a conditional Notion form, with required fields per work type.
3. **Moved intake from Linear to Notion**, with a private pilot, a parallel run and a single launch day.
4. **Put AI on the busywork, people on the decisions:** an agent keeps Slack threads and ticket comments in sync, another writes a pre-triage comment on every new request, and a daily digest shows what's new, due, blocked and delivered.
5. **Co-designed it with the team:** "waiting on", the final artwork folder and the name-free overdue list all came from the people using it.

## Results, two months in

- Open request queue down **68%** (41 to 13), well below the quarter's target of 25
- Tickets older than 90 days: **14 to 2**, both inherited from the old tool
- Median wait before triage: about **70h to 43h**
- About **83%** of new requests arrive tagged with requester and work type, up from about 1% (measured two weeks after launch)

The specs behind each automation are in [claude-ops-toolkit/automations](https://github.com/nathalyasantiago/claude-ops-toolkit/tree/main/automations).
