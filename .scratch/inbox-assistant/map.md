# Map: InboxPilot AI v1

Label: wayfinder:map

## Destination

A short written spec for version 1, with the tech stack chosen, ready for Collins to build.

## Notes

- Domain: LLM email classification and extraction, built as a portfolio project for AI engineering and forward deployed engineering roles. Use the vocabulary in [CONTEXT.md](../../CONTEXT.md).
- Collins knows TypeScript, JavaScript and Node.js, is new to Python and AI engineering, and has 8 hours a week. Explain Python by comparison with TypeScript.
- Skills for every session: grilling, domain-modeling.
- Plan only: tickets produce decisions, not the build.
- Machine: Windows 11, Python 3.14 (run with `py`), Node 24.

Agreed while charting (standing constraints, not reopened by tickets):

- Python for the AI and backend work; TypeScript for the web dashboard.
- Sort all email; extract details only from job emails.
- One user (Collins). The public demo uses a made-up inbox.
- Email text may go to a paid cloud AI API once its data terms are checked; send only what is needed.
- Total running cost: at most $10 a month.
- Results appear in a simple web dashboard. Runs are started by hand.
- Gmail access is read-only.
- Collins writes the Python and AI parts.

## Decisions so far

- [AI provider facts](issues/01-ai-provider-facts.md): Anthropic, OpenAI and Google all fit the budget; the Gemini free tier is ruled out for real email.
- [Gmail access facts](issues/02-gmail-access-facts.md): free read-only access works through Personal mode; a Google rule from 1 February 2027 may require its MCP server instead of the REST API.
- [Category rules](issues/03-category-rules.md): one of six categories per email, by main purpose; ties go to the category that would hurt most to miss.
- [Job details to extract](issues/05-job-details.md): a short list of details with six statuses; missing details stay blank, and uncertain links between emails are shown as possible matches.
- [Recruiter follow-up](issues/11-recruiter-follow-up.md): show the recruiter's details, a link to the original email, and a copy button for searching LinkedIn by hand; Collins writes every message.
- [Choose the AI provider and model](issues/04-choose-ai-provider.md): Claude Haiku 5.5, with GPT-6 Luna as runner-up; send the sender, subject, date and up to about 6,000 characters of text, with links swapped for labels.
- [Accuracy measurement and target](issues/06-accuracy-target.md): 150 made-up emails, 100 of them kept for a final test; at least 90 sorted correctly, at most 1 of 34 application updates missed, and almost no made-up details.

## Not yet specified

- What happens when the AI is unsure, wrong, or returns something unusable, and whether Collins can correct it, including confirming a possible match.
- How to defend against emails containing instructions aimed at the AI.
- How the public demo is hosted and shown without exposing real email.
- The build order: which slice comes first, and what counts as done for each.
- What evidence the portfolio write-up needs, so the build captures it along the way.

## Out of scope

- Automatic daily runs: next version, once manual runs are trusted.
- Changing the mailbox (labels, drafts, deleting): v1 is read-only.
- Other people connecting their Gmail: brings Google approval and privacy duties.
- Subscription renewal dates and prices: v1 only sorts subscriptions; extraction comes next.
- Extracting the individual jobs from job alerts, or matching them to skills: a version 2 idea.
- AI-suggested messages to recruiters: a second AI feature needing its own quality checks; a version 2 idea.
