# Recruiter follow-up

Type: grilling
Status: resolved
Blocked by: 05

## Question

How does v1 help Collins contact the recruiter behind a job opening or application update, including through LinkedIn? Does it stop at showing the contact and a LinkedIn link, or also suggest a message for Collins to send?

## Comments

Requested by Collins while resolving "Category rules". Starting recommendation, not yet agreed: show the recruiter's name, agency and email with a link to a LinkedIn search, and have Collins send every message personally. Confirm LinkedIn's current rules on automation first.

Research done 2026-12-24: [linkedin-rules.md](../research/linkedin-rules.md). LinkedIn bans automated messaging and scraping. Its User Agreement also restricts deep links, which may cover the LinkedIn search link in the starting recommendation.

## Answer

v1 shows how to reach the recruiter. Collins writes and sends every message.

- **Shown:** the recruiter's name, agency, email and phone, plus a link that opens the original email in Gmail. Missing details show as "not stated".
- **LinkedIn:** a button copies the recruiter's name and agency, for Collins to paste into LinkedIn's search. The dashboard does not link to LinkedIn, because its User Agreement restricts deep links and it is unclear whether a private tool is covered.
- **Never:** automated LinkedIn messages, invitations, or profile lookups.
- **Suggested messages** are left out of v1: they would be a second AI feature needing its own quality checks. They are a version 2 idea.
