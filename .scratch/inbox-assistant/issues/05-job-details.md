# Job details to extract

Type: grilling
Status: resolved
Blocked by: 03

## Question

Which details are pulled from job openings and application updates, which may be missing, and how are several emails about one application linked?

## Comments

From "Category rules": decide whether job alerts are only sorted or also have details extracted. Include recruiter name, agency and contact details among the candidates, as "Recruiter follow-up" depends on them.

## Answer

| Detail | Job opening | Application update |
|---|---|---|
| Company and job title | Yes | Yes |
| Recruiter's name, agency, email, and phone | Yes | Yes |
| Location, and remote/hybrid/on-site | Yes | No |
| Salary | Yes | No |
| Link to the job or application | Yes | Yes |
| Status | No | Yes |
| Next step and its deadline | Yes | Yes |
| Interview date and time | No | Yes |

- **Received date** comes from Gmail, not the AI.
- **Missing details:** any detail may be missing. It is left blank and shown as "not stated"; the AI never guesses.
- **Statuses:** in discussion, applied, assessment, interview, offer, rejected. The newest email sets the status, unless it doesn't clearly change it.
- **Linking emails into an application:** link when they share a Gmail conversation and role, or the same company and job title. If unsure, keep them separate and show "possible match".
- **Job alerts** are sorted and linked to the original email only.
