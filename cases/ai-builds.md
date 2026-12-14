# AI Builds

Tools, agents and apps I've built with Claude to take repetitive work off people's plates.

## Job alert triage agent
A scheduled agent that runs every hour during working hours, reads new job alerts from Gmail, scores each one against a defined profile, discards bad fits and delivers the good ones with a tailored cover letter draft. Built on Claude with Gmail and Notion. The screening logic is in [claude-ops-toolkit](https://github.com/nnathalyasantiago-cmd/claude-ops-toolkit/tree/main/skills/job-fit-screener).

## Morning Sunshine
A calm morning ritual app on one screen: weather, a world brief, a daily read, one thing to learn and three small goals. No social feed. Built with Claude Code, deployed on Vercel.
**Live:** [morning-sunshine-green.vercel.app](https://morning-sunshine-green.vercel.app)

## Prospecting CRM in Notion
A pipeline of segmented databases (by industry and channel) tracking every contact, follow-up, reply and outcome, with Claude updating rows as outreach happens.

## Instagram comment-to-DM automation (technical scoping)
Scoped and priced a self-hosted replacement for a paid DM tool for a marketing company: open-source base, Vercel plus a worker queue, Meta Graph API permissions, App Review risk, token refresh and maintenance runbook.

## Brand-aware deliverables
A Claude skill that applies a brand's palette and typography to every PDF, deck and artifact by default. Template in [claude-ops-toolkit](https://github.com/nnathalyasantiago-cmd/claude-ops-toolkit/tree/main/skills/brand-identity).
