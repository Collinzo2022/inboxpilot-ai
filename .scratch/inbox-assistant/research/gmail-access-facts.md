# Gmail access facts

Ticket: [02-gmail-access-facts](../issues/02-gmail-access-facts.md). Checked 2026-12-23 against official pages.

Facts and trade-offs only; the choice of connection belongs to a later ticket. "Inference" marks my reading of a source. "Unverified" marks something no official page settled.

## What matters most

1. `gmail.readonly` is the narrowest ordinary scope that returns message bodies. It is a restricted scope.
2. Google now has a **Personal mode** for single-user apps: no verification, no unverified-app screen, no user cap, no 7-day expiry.
3. From **1 February 2027**, Google's Workspace AI Tools Addendum requires some AI-connected tools to use Google's MCP servers or CLI instead of the Gmail REST API. Its wording may cover this tool. See section 3.
4. The Gmail API costs nothing on the default tier.

## 1. Scopes

| Scope | Reads bodies? | Can change mail? | Class |
|---|---|---|---|
| `gmail.readonly` | Yes ("View your email messages and settings") | No | Restricted |
| `gmail.metadata` | No (labels and headers only) | No | Restricted |
| `gmail.modify` | Yes | Yes, except immediate permanent deletion | Restricted |
| `https://mail.google.com/` | Yes | Yes, including permanent deletion | Restricted |

Source for the table: https://developers.google.com/workspace/gmail/api/auth/scopes

- With `gmail.metadata`, the `full` and `raw` message formats are unavailable. Source: https://developers.google.com/workspace/gmail/api/reference/rest/v1/Format
- With `gmail.metadata`, the `q` search parameter is also unavailable. Source: https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.messages/list
- The sensitive-class `gmail.addons.*` read scopes work only while a Google Workspace add-on is running, so they do not suit a standalone script (last part is inference). Source: https://developers.google.com/workspace/gmail/api/auth/scopes

## 2. OAuth setup for one user

| | Personal mode | External, Testing | External, In production, unverified |
|---|---|---|---|
| Who can sign in | Only the Google Account that created it | Up to 100 listed test users | Any Google Account, up to the cap |
| Warning screen | None | Tester warning | Unverified-app warning |
| User cap | None | 100 test users | 100 new users over the project's lifetime |
| 7-day expiry | No | **Yes**, including the refresh token | Not listed; the 7-day rule names only Testing |
| Can change type later | No, permanent | n/a | n/a |

Source for the table, except where noted below: https://support.google.com/cloud/answer/15549945?hl=en

- The 7-day rule covers External projects in Testing, unless the only scopes are name, email address and profile. Gmail scopes are therefore caught. Source: https://developers.google.com/identity/protocols/oauth2#expiration
- An existing External or Internal project cannot be switched to Personal mode. Source: https://support.google.com/cloud/answer/13464323?hl=en
- Personal mode setup offers a Desktop app client and creates the project and client in one flow. Source: https://support.google.com/cloud/answer/15544987?hl=en

**Refresh tokens can stop working in any status.** Listed causes include: access revoked, six months without use, a password change when the token has Gmail scopes, time-based access ending, and more than 100 live tokens per account per client. Source: https://developers.google.com/identity/protocols/oauth2#expiration

**Personal-use exemption from verification**
- Apps used only by you, or by a few people you know personally, need not be submitted for review. Source: https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification
- Google's OAuth policy defines personal use as not shared, or used by fewer than 100 people you know, and excludes it from "production" apps. Source: https://developers.google.com/identity/protocols/oauth2/policies

**Security assessment**
- It is the final step of restricted-scope review, and Google contacts the developer when it is due. Source: https://support.google.com/cloud/answer/13465431?hl=en
- It applies to apps that can access restricted data from or through a third-party server. Source: https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification
- Inference: an app exempt from review would not reach this step. No page found says outright that personal apps are exempt from the assessment, so that exact point is **unverified**.

## 3. Sending Gmail data to a third-party AI service

### The policies still apply to personal apps
- All apps using Google APIs must follow the User Data Policy, verified or not. Source: https://support.google.com/cloud/answer/13464323?hl=en
- The stated carve-out from the extra restricted-scope requirements is for apps used within your own organization or domain. No personal-use carve-out was found. Source: https://developers.google.com/workspace/workspace-api-user-data-developer-policy

### What the policies allow and forbid
- Transfers are allowed to provide a user-facing feature, with the user's consent. Source: https://developers.google.com/workspace/workspace-api-user-data-developer-policy
- Productivity tools, including generative AI summaries, are an approved Gmail use. "Applications that export email on a one-time or manual basis" are not allowed. Source: https://developers.google.com/workspace/workspace-api-user-data-developer-policy
- Data may not be used to create, train or improve AI models beyond that user's own personalized model. Source: https://developers.google.com/workspace/workspace-api-user-data-developer-policy
- Google's FAQ is stricter in tone: user data "must only be used for personalized models" and must not be stored with foundation models. Its definition of a foundation model turns partly on use beyond the action the user directed. Whether a no-training, no-retention call to a general cloud LLM satisfies this is **unverified**. Source: https://support.google.com/cloud/answer/13463817?hl=en
- Required security measures include encrypting stored user data and tokens, and protecting against prompt injection. Source: https://developers.google.com/workspace/workspace-api-user-data-developer-policy
- The API terms bar building databases or permanent copies of returned content unless the content owner or the law permits it. This bears on the stored-data ticket. Source: https://developers.google.com/terms

### New: the Workspace AI Tools Addendum
- Takes effect and is enforced from 1 February 2027. Source: https://developers.google.com/workspace/guides/quota-usage-tiers
- A tool must use a Google MCP server (defined to include Google's Workspace CLI) if it is, or is driven by, an AI agent, harness or model, **or** if it "systematically retrieves user data for indexing, embedding, or querying by an AI model". Source: https://workspace.google.com/terms/ai-tools/
- The only exception is certification by a Workspace administrator for internal use. Source: https://workspace.google.com/terms/ai-tools/
- That exception needs a Workspace super administrator, so a consumer account cannot use it (last part is inference). Source: https://developers.google.com/workspace/guides/quota-dashboard
- It also bars using the data for model training, fine-tuning or "evaluation dataset building", and keeping user data after access is disconnected or revoked. This bears on the accuracy-target and stored-data tickets. Source: https://workspace.google.com/terms/ai-tools/
- **Unverified: does it cover this tool?** A script that fetches mail and sends it to an LLM for classification plausibly matches the "systematically retrieves" wording. Other Google pages speak only of "external AI agents or similar access tools". No page found addresses a personal script on a consumer account.
- **Unverified: what enforcement does.** One page says such tools "must" use MCP or the CLI. The same page says tools that call REST directly are "limited to Standard Tier quotas", which suggests throttling, not blocking. Source: https://developers.google.com/workspace/guides/quota-usage-tiers

### What the MCP or CLI route looks like
- Google documents Personal mode setup for its Gmail MCP server. The OAuth client must be marked as used by an AI-powered agent. Source: https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server
- The server has `search_threads`, `get_thread` and `get_message`. It lists no history or "changes since" tool. Source: https://developers.google.com/workspace/gmail/api/reference/mcp
- It also has tools that send and change mail; tool calls are limited by the scopes granted. Source: https://developers.google.com/workspace/gmail/api/guides/configure-mcp-server
- The CLI, `gwscli`, runs on Windows and supports read-only sign-in with `--bundle=readonly`. Google warns against fixed command signatures in scripts because commands can change. Source: https://developers.google.com/workspace/guides/workspace-cli

## 4. Quotas, cost and fetching new mail

### Cost
- The Standard Tier is the default, needs no billing account and never produces a charge. Excess requests are throttled. Source: https://developers.google.com/workspace/guides/quota-usage-tiers
- Charges starting 1 April 2027 affect only projects that opt in to the Scaled Tier. Source: https://developers.google.com/workspace/guides/quota-usage-tiers

### Limits
| Item | Value |
|---|---|
| Per user, per project, per minute | 6,000 units |
| Per project, per minute | 1,200,000 units |
| `messages.get`, full or raw | 60 units |
| `messages.get`, metadata or minimal | 20 units |
| `messages.list` | 5 units |
| `history.list` | 2 units |
| Gmail MCP server, Standard Tier | 5,000 requests a day per project |
| MCP `search_threads` | Counts as 10 daily requests |

Source for the table: https://developers.google.com/workspace/gmail/api/guides/quotas

Calculated from the table: about 100 full messages a minute at most.

### Fetching only new mail
| Method | How it works | Trade-off |
|---|---|---|
| History API | Save a `historyId`; ask for changes since then | Precise and cheap, but IDs expire |
| Search query | `messages.list` with `q`, such as `after:` | Simple and stateless; overlaps must be skipped by message ID (inference) |

- History is typically available for at least a week, sometimes only hours. An expired ID returns HTTP 404 and requires a full sync. Source: https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.history/list
- Inference: a hand-run tool may be left for longer than a week, so the history route needs a fallback.
- Search dates mean midnight Pacific time. Passing seconds since 1970 is exact. Source: https://developers.google.com/workspace/gmail/api/guides/filtering
- `messages.list` returns only message and thread IDs, up to 500 a page; each message needs a separate `messages.get`. Source: https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.messages/list

## 5. Alternatives

| | Gmail API, `gmail.readonly` | IMAP with app password | Takeout export |
|---|---|---|---|
| Read-only enforced by Google | Yes | No such option documented | Yes, it is a copy |
| Cloud project needed | Yes | No | No |
| New mail only | Yes | Yes | No |
| Main drawback | OAuth setup; Addendum question | Broad credential on disk | Manual, slow, whole-mailbox snapshots |

The table summarizes the sourced points here and above.

### IMAP with an app password
- App passwords need 2-Step Verification. Google says they "aren't recommended". They are revoked when the account password changes. Source: https://support.google.com/accounts/answer/185833?hl=en
- That page describes an app password as giving permission to access the Google Account and mentions no read-only or Gmail-only option. The absence of any such option is **unverified** beyond this. Source: https://support.google.com/accounts/answer/185833?hl=en
- The code can choose to behave read-only. IMAP's `EXAMINE` opens a mailbox read-only, and `BODY.PEEK` reads without marking mail as seen. Source: https://www.rfc-editor.org/rfc/rfc3501
- In Python, that is `select(..., readonly=True)` in the built-in `imaplib`. Source: https://docs.python.org/3/library/imaplib.html
- This limits the code, not the password: anyone holding the password could connect without it (inference).
- IMAP with OAuth is no narrower: it needs the full `https://mail.google.com/` scope. Source: https://developers.google.com/workspace/gmail/imap/xoauth2-protocol
- IMAP is always on for personal accounts. Source: https://support.google.com/mail/answer/7126229?hl=en
- Gmail's IMAP supports Gmail search syntax through `X-GM-RAW` and stable IDs through `X-GM-MSGID`. Source: https://developers.google.com/workspace/gmail/imap/imap-extensions
- **Unverified:** whether the API policies or the Addendum reach app-password IMAP.

### Google Takeout
- Exports include content, headers, attachments and labels. Source: https://support.google.com/mail/answer/10016932?hl=en
- Date ranges are not supported. Scheduled exports run every two months for a year. Archives take minutes to days, expire in about 7 days and allow 5 downloads. Labels are kept in an `X-Gmail-Labels` header. Source: https://support.google.com/accounts/answer/3024190?hl=en
- Python's built-in `mailbox` module reads mbox files. Source: https://docs.python.org/3/library/mailbox.html
- **Unverified:** that the export is in mbox format. Only community posts said so, not the official pages checked.

## 6. Python libraries and stored credentials

- The quickstart installs `google-api-python-client`, `google-auth-httplib2` and `google-auth-oauthlib`. Source: https://developers.google.com/workspace/gmail/api/quickstart/python
- `google-api-python-client` is officially supported but in maintenance mode: fixes only, no new features. It supports Python 3.14. Source: https://github.com/googleapis/google-api-python-client
- Latest release seen: `google-api-python-client` 2.204.1. Source: https://pypi.org/project/google-api-python-client/
- Latest release seen: `google-auth-oauthlib` 1.6.0, which also lists Python 3.14. Source: https://pypi.org/project/google-auth-oauthlib/

**Where the quickstart puts secrets**, both in the working directory:

| File | Holds |
|---|---|
| `credentials.json` | The app's OAuth client details, downloaded from Google |
| `token.json` | Your access and refresh tokens, created at first sign-in |

- Changing scopes means deleting `token.json` and signing in again. Google calls this setup suitable for a testing environment. Source: https://developers.google.com/workspace/gmail/api/quickstart/python
- The sample writes `token.json` as plain JSON. Source: https://developers.google.com/workspace/gmail/api/quickstart/python
- Google's policy says to encrypt stored tokens and never commit client credentials to a public repository. Source: https://developers.google.com/identity/protocols/oauth2/policies
- The quickstart selects the Internal audience, which is for organizations. A consumer account needs Personal mode or External. Sources: https://developers.google.com/workspace/gmail/api/quickstart/python and https://support.google.com/cloud/answer/15549945?hl=en

## Still unverified

1. Whether the AI Tools Addendum covers a personal classification script on a consumer account, and what enforcement does to it.
2. Whether a general cloud LLM call meets the FAQ's "personalized models" wording.
3. An explicit statement that personal apps are exempt from the security assessment.
4. Whether app passwords can be restricted, and whether API policies reach app-password IMAP.
5. That Takeout's Gmail export is mbox, from an official page.
6. Nothing here was tested against a real account or the Google Cloud console.
