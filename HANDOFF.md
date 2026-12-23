# InboxPilot AI: handoff

Updated 2026-12-23. Read this first, then the [planning map](.scratch/inbox-assistant/map.md), which holds the goal, constraints, and decisions.

## Where we are

Planning only; no application code exists. Three decisions are resolved: "AI provider facts", "Gmail access facts", and "Category rules". Eight remain.

## Next step

Resolve [Job details to extract](.scratch/inbox-assistant/issues/05-job-details.md). Collins is thinking about what to see at a glance for each application. It unblocks [Recruiter follow-up](.scratch/inbox-assistant/issues/11-recruiter-follow-up.md) and, through it, the dashboard.

Also ready: "Choose the AI provider and model", "Accuracy measurement and target", and "Choose the Gmail connection".

## Working agreements

- One decision per session. Ask questions in numbered rounds, each with a recommended answer.
- Use plain language, and explain Python by comparison with TypeScript.
- Collins makes the decisions and will write the Python and AI parts.

## Watch out for

- A Google rule from 1 February 2027 may affect the Gmail connection and bars using Gmail data to build evaluation datasets. Whether it covers this tool is unverified; see the [Gmail findings](.scratch/inbox-assistant/research/gmail-access-facts.md).
- LinkedIn's rules on automated messaging have not been researched yet.
- This repository is public. Never commit real emails, credentials, or tokens.

## Tracker

Tickets are local Markdown files in `.scratch/inbox-assistant/issues/`, not GitHub issues. `Status:` is `open`, `claimed`, or `resolved`, and `Blocked by:` lists ticket numbers.

## Suggested skills

- `wayfinder`: run it with "job details" to continue
- `grilling` and `domain-modeling`: used within each decision
- `research`: for LinkedIn's current rules
- `prototype`: for the dashboard decision
- `to-spec`: once every decision is resolved
