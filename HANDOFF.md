# InboxPilot AI: handoff

Updated 2026-12-24. Read this first, then the [planning map](.scratch/inbox-assistant/map.md), which holds the goal, constraints, and decisions.

## Where we are

Planning only; no application code exists. Five decisions are resolved: "AI provider facts", "Gmail access facts", "Category rules", "Job details to extract", and "Recruiter follow-up". Six remain.

## Next step

Resolve [Choose the AI provider and model](.scratch/inbox-assistant/issues/04-choose-ai-provider.md). The provider research is already done.

Also ready: "Accuracy measurement and target", "Choose the Gmail connection", and "Dashboard shape".

## Working agreements

- One decision per session. Ask questions in numbered rounds, each with a recommended answer.
- Use plain language, and explain Python by comparison with TypeScript.
- Collins makes the decisions and will write the Python and AI parts.

## Watch out for

- A Google rule from 1 February 2027 may affect the Gmail connection and bars using Gmail data to build evaluation datasets. Whether it covers this tool is unverified; see the [Gmail findings](.scratch/inbox-assistant/research/gmail-access-facts.md).
- LinkedIn bans automated messaging and restricts deep links, so the dashboard must not link to LinkedIn; see the [LinkedIn findings](.scratch/inbox-assistant/research/linkedin-rules.md).
- This repository is public. Never commit real emails, credentials, or tokens.

## Tracker

Tickets are local Markdown files in `.scratch/inbox-assistant/issues/`, not GitHub issues. `Status:` is `open`, `claimed`, or `resolved`, and `Blocked by:` lists ticket numbers.

## Suggested skills

- `wayfinder`: run it with "choose the AI provider" to continue
- `grilling` and `domain-modeling`: used within each decision
- `prototype`: for the dashboard decision
- `to-spec`: once every decision is resolved
