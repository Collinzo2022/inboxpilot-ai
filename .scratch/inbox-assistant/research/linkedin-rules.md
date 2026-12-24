# LinkedIn rules on automation, links and messaging

Ticket: [Recruiter follow-up](../issues/11-recruiter-follow-up.md). Checked 2026-12-24 against official pages.

Facts and trade-offs only; the ticket holds the decision. "Inference" marks a reading of a source. "Unverified" marks something no official page settled. This is not legal advice.

## What matters most

1. Automated messaging, automated contact-adding and scraping are banned.
2. **Linking is restricted too.** The User Agreement bars deep links to LinkedIn, other than to promote your own profile or a group, without LinkedIn's consent. A "search LinkedIn for this recruiter" button may fall under this.
3. No rule was found against a person sending, by hand, a message that a tool helped draft.
4. The official APIs for messaging and for looking up other members need LinkedIn's approval.

## User Agreement

Effective 3 November 2025. Source: https://www.linkedin.com/legal/user-agreement

| Clause | What it bars |
|---|---|
| 8.2(2) | Software, scripts, robots, crawlers or browser add-ons that scrape or copy the service, including profiles |
| 8.2(3) | Bypassing use limits, such as those on search results and profiles |
| 8.2(12) | Deep-linking "for any purpose other than to promote your profile or a Group" without consent |
| 8.2(13) | Bots or other unauthorized automation that access the service, add contacts, or send messages |

- Penalties include limits on contacting members, and account restriction, suspension or termination (3.4).
- Users must review and edit content from LinkedIn's own generative AI features before sharing it (3.6). No duty to disclose AI use was found.

## Help pages

- Unauthorized software that copies data or automates activity is not permitted, and this includes AI agents. Listed signs of a prohibited tool include performing actions on LinkedIn automatically or through your interaction with the tool. Source: https://www.linkedin.com/help/linkedin/answer/a1341387
- The same rule and penalties appear in: https://www.linkedin.com/help/linkedin/answer/a1340567

## Official APIs

| API | Who can use it | Source |
|---|---|---|
| Messages | Approved partners; first-degree connections or existing conversations only | https://learn.microsoft.com/en-us/linkedin/shared/integrations/communications/messages |
| Profile (other members) | Approved developers; their data may never be stored | https://learn.microsoft.com/en-us/linkedin/shared/integrations/people/profile-api |
| Handle Lookup (email to member) | Approved developers | https://learn.microsoft.com/en-us/linkedin/shared/integrations/people/handle-lookup |

Even approved partners must show an editable draft and wait for the member to send it (Messages page above).

## Messaging recruiters from a free account

Read from search extracts of these help pages, not the full pages:

- Free accounts can directly message only their connections. Source: https://www.linkedin.com/help/linkedin/answer/a554575
- Free accounts get up to five personalized invitations, each up to 200 characters. Another help page reportedly makes this a monthly allowance. Source: https://www.linkedin.com/help/linkedin/answer/a6239760

Inference: replying to the recruiter's email is usually the easier route, because the tool starts from an email they sent.

## Still unverified

1. Whether 8.2(12) covers a private, single-user page linking to a LinkedIn search that the user clicks. The clause is broadly worded, and no page read addresses this case.
2. How, or whether, LinkedIn enforces that clause against ordinary links.
3. An explicit statement that hand-sent, tool-drafted messages are allowed. The pages are silent.
