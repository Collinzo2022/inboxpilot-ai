# InboxPilot AI: handoff

Updated 2026-12-24. Read this first, then the [planning map](.scratch/inbox-assistant/map.md), which holds the goal, constraints, and decisions.

## Where we are

Planning only; no application code exists. Seven decisions are resolved: "AI provider facts", "Gmail access facts", "Category rules", "Job details to extract", "Recruiter follow-up", "Choose the AI provider and model", and "Accuracy measurement and target". Four remain.

## Next step

Resolve [Choose the Gmail connection](.scratch/inbox-assistant/issues/07-gmail-connection.md). "What is stored, and where" waits on it.

Also ready: "Dashboard shape".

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

- `wayfinder`: run it with "Gmail connection" to continue
- `grilling` and `domain-modeling`: used within each decision
- `prototype`: for the dashboard decision
- `to-spec`: once every decision is resolved
