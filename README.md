# Job-Search Inbox Assistant

An AI tool that will read a job seeker's Gmail (read-only), sort each email into one of six categories, and pull out the details that matter from job emails.

**Status: planning.** No application code yet. The decisions are being worked through one at a time before the build starts.

## What version 1 will do

- Sort email into application updates, job openings, job alerts, subscriptions, newsletters, and other
- Extract details from job emails
- Help with following up with recruiters
- Show the results in a web dashboard
- Measure its accuracy against a labelled test set

Python for the AI and backend, TypeScript for the dashboard. The rest of the stack is still being decided.

## Where things are

- [Planning map](.scratch/inbox-assistant/map.md): goal, decisions so far, and what is out of scope
- [Decision tickets](.scratch/inbox-assistant/issues): one file per decision
- [Research](.scratch/inbox-assistant/research): AI provider and Gmail access findings, with sources
- [Glossary](CONTEXT.md): what each category means
- [Handoff](HANDOFF.md): how to pick the work up again

## Privacy

No real emails, credentials, or tokens belong in this repository. The public demo will use a made-up inbox.
