# Gmail access facts

Type: research
Status: resolved

## Question

What does read-only Gmail access need for a single-user personal app? Cover scopes, unverified/testing status, token expiry, quotas, fetching only new mail, and alternatives such as IMAP or a Takeout export.

## Answer

Read-only access for one user is free and workable: scope `gmail.readonly` with Google's single-user Personal mode, which has no verification, warning screen, or 7-day sign-in expiry. The mode is permanent per project.

Main risk: from 2027-02-01 Google's Workspace AI Tools Addendum requires some AI tools to use Google's MCP server or CLI instead of the Gmail REST API. Whether it covers this tool is unverified.

IMAP (app password not known to be restrictable to read-only) and Takeout (manual snapshots) are the fallbacks.

Full findings and sources: [gmail-access-facts.md](../research/gmail-access-facts.md)
