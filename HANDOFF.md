# InboxPilot AI: handoff

Updated 2026-12-24. Read this first, then the [planning map](.scratch/inbox-assistant/map.md), which holds the goal, constraints, and decisions.

## Where we are

Planning only; no application code exists. Six decisions are resolved: "AI provider facts", "Gmail access facts", "Category rules", "Job details to extract", "Recruiter follow-up", and "Choose the AI provider and model". Five remain.

## Next step

Resolve [Accuracy measurement and target](.scratch/inbox-assistant/issues/06-accuracy-target.md). Settle first whether the test emails are real or made up, given the Google rule below.

Also ready: "Choose the Gmail connection" and "Dashboard shape".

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

- `wayfinder`: run it with "accuracy target" to continue
- `grilling` and `domain-modeling`: used within each decision
- `prototype`: for the dashboard decision
- `to-spec`: once every decision is resolved
