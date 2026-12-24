# AI provider facts

Checked on 2026-12-23 against official Anthropic, OpenAI and Google pages. Facts and trade-offs only; choosing the provider is a separate ticket.

Prices are USD per million tokens, before tax. "Batch" means submitting many requests at once and waiting up to 24 hours for results.

## Short answer

- All three providers have a small model that fits the $10 budget at the assumed volume, including the one-off backfill.
- Cheapest current models: `claude-haiku-5-5` and `gpt-6-luna`, at the same $0.10 input / $0.50 output. Google's cheapest for a new account is `gemini-3.1-flash-lite` at $0.25 / $1.50.
- All three support schema-enforced JSON, with Pydantic, in their official Python SDKs.
- None of the three trains its general models on paid API data by default. **The Gemini free tier does use your data, allows human review, and tells you not to submit personal information.**
- The biggest cost risk is hidden "thinking" tokens, which are billed as output.

## 1. Models and prices

| Model ID | Input | Output | Batch input / output | Notes | Source |
| --- | --- | --- | --- | --- | --- |
| `claude-haiku-5-5` | $0.10 | $0.50 | $0.05 / $0.25 | Prompts up to 100,000 tokens. Retires no sooner than 2027-10-07 | [model page](https://platform.claude.com/docs/en/models/haiku-5-5/overview), [batch](https://platform.claude.com/docs/en/build-with-claude/batch-processing) |
| `claude-haiku-4-5-20251001` | $1.00 | $5.00 | $0.50 / $2.50 | Older. Its "not sooner than" retirement date (2026-10-15) has passed, though it is still listed active | [pricing](https://platform.claude.com/docs/en/about-claude/pricing), [deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) |
| `gpt-6-luna` | $0.10 | $0.50 | $0.05 / $0.25 | Prompts up to 272,000 tokens. Not available on OpenAI's Free usage tier | [pricing](https://developers.openai.com/api/docs/pricing), [model page](https://developers.openai.com/api/docs/models/gpt-6-luna) |
| `gpt-5.6-luna` | $0.20 | $1.20 | $0.10 / $0.60 | Previous generation | [pricing](https://developers.openai.com/api/docs/pricing) |
| `gpt-5.4-mini` | $0.75 | $4.50 | $0.375 / $2.25 | Older | [pricing](https://developers.openai.com/api/docs/pricing) |
| `gemini-3.1-flash-lite` | $0.25 | $1.50 | $0.125 / $0.75 | Earliest shutdown 2027-05-07 | [pricing](https://aistudio.google.com/docs/pricing), [deprecations](https://aistudio.google.com/docs/deprecations) |
| `gemini-3.5-flash-lite` | $0.30 | $2.50 | $0.15 / $1.25 | No shutdown date announced | [pricing](https://aistudio.google.com/docs/pricing), [deprecations](https://aistudio.google.com/docs/deprecations) |
| `gemini-helium` | $1.50 | $7.50 | $0.75 / $3.75 | Newer and larger, for comparison | [pricing](https://aistudio.google.com/docs/pricing) |

Models to avoid starting on:

- `gpt-4o-mini` and `gpt-4.1-mini` shut down on 2027-01-14, and `gpt-5.4-nano` on 2027-04-01. OpenAI names `gpt-6-luna` as the replacement. [Source](https://developers.openai.com/api/docs/deprecations)
- `gemini-2.5-flash-lite` is cheap ($0.10 / $0.40, [pricing](https://aistudio.google.com/docs/pricing)), but access requires prior Gemini 2.5 use. [Source](https://aistudio.google.com/docs/deprecations)
- `gemini-3.8-flash` doubles from $0.75 / $3.75 to $1.50 / $7.50 on 2027-01-01. [Source](https://aistudio.google.com/docs/pricing)

### Thinking tokens

| Model | Default | Can it be turned off? | Source |
| --- | --- | --- | --- |
| `claude-haiku-5-5` | On, `medium` effort | Yes: `thinking: {"type": "disabled"}` at `high` effort or below | [effort](https://platform.claude.com/docs/en/build-with-claude/effort), [billed as output](https://platform.claude.com/docs/en/build-with-claude/thinking) |
| `gpt-6-luna` | On, `medium` effort | Yes: `reasoning.effort` set to `none` | [model page](https://developers.openai.com/api/docs/models/gpt-6-luna) |
| `gemini-3.1-flash-lite`, `gemini-3.5-flash-lite` | `minimal` | `minimal` is described as "near-off"; no full off setting is listed | [thinking](https://aistudio.google.com/docs/thinking), [billed as output](https://aistudio.google.com/docs/pricing) |

### Classification-only endpoints

OpenAI ([Decisions](https://developers.openai.com/api/docs/guides/decisions), using `gpt-6-luna`) and Google ([Decisions API](https://aistudio.google.com/docs/decisions-api), using `gemini-decision-2` at [$0.10 input and no output charge](https://aistudio.google.com/docs/pricing)) both offer endpoints that pick from a fixed list and return probabilities or a confidence value. They do not extract free text such as a company name; OpenAI points to Structured Outputs for that. They could help with the "AI is unsure" question, at the cost of a second kind of call.

## 2. Structured output in Python

| | Anthropic | OpenAI | Google |
| --- | --- | --- | --- |
| Pydantic route | `client.messages.parse(output_format=Model)` | `client.responses.parse(text_format=Model)` | Pass `Model.model_json_schema()` as the schema, then call `Model.model_validate_json()` |
| Returns a typed object | Yes, `parsed_output` | Yes, `output_parsed` | The documented examples validate as a separate step |
| Small models covered | `claude-haiku-5-5` | `gpt-6-luna` | Both Flash-Lite models |
| Source | [docs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) | [SDK helpers](https://github.com/openai/openai-python/blob/main/helpers.md), [model page](https://developers.openai.com/api/docs/models/gpt-6-luna) | [docs](https://aistudio.google.com/docs/structured-output), [3.1](https://aistudio.google.com/docs/models/gemini-3.1-flash-lite), [3.5](https://aistudio.google.com/docs/models/gemini-3.5-flash-lite) |

Limits that affect the build:

- **Anthropic:** a refusal or the token limit can end a response early, so check the stop reason. String lengths are not enforced. [Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- **OpenAI:** you must still handle refusals and incomplete responses. Every field must be `required`; use `null` for missing values. [Source](https://developers.openai.com/api/docs/guides/structured-outputs)
- **Google:** supports a subset of JSON Schema and silently ignores some rules, such as string lengths. Values can still be wrong even when the JSON is valid. [Source](https://aistudio.google.com/docs/structured-output)

A schema guarantees the shape of the answer, not that the answer is right. (Inference, consistent with the Google and OpenAI pages above.)

For TypeScript comparison, Pydantic plays roughly the role Zod does; the Anthropic and OpenAI docs show the two side by side.

## 3. Data terms

| | Anthropic API | OpenAI API | Gemini paid | Gemini free |
| --- | --- | --- | --- | --- |
| Used for general model training by default | [No](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training) | [No](https://developers.openai.com/api/docs/guides/your-data), but see the safety exception below | [No](https://aistudio.google.com/docs/terms) | [**Yes**](https://aistudio.google.com/docs/terms) |
| Standard retention | [Deleted within 30 days](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data) | [Abuse logs up to 30 days](https://developers.openai.com/api/docs/guides/your-data) | [55 days for abuse monitoring](https://aistudio.google.com/docs/usage-policies) | 55 days for abuse monitoring (same page); retention of data used for product improvement is unverified |
| Longer retention | [Flagged content up to 2 years, safety scores up to 7 years](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data) | [If required by law or to prevent harm](https://developers.openai.com/api/docs/guides/your-data) | [Developer logs, see below](https://aistudio.google.com/docs/logs-policy) | Unverified |
| Human review | [Only for safety review or incident response](https://platform.claude.com/docs/en/manage-claude/access-transparency) (page describes an optional audit feature) | [Authorised staff for support, abuse and legal reasons; contractors for abuse review](https://openai.com/enterprise-privacy/) | [Authorised staff may assess flagged content](https://aistudio.google.com/docs/usage-policies) | [**Reviewers may read, annotate and process input and output**](https://aistudio.google.com/docs/terms) |

Details worth knowing:

- **Gemini free tier:** the terms say, "Do not submit sensitive, confidential, or personal information to the Unpaid Services." [Source](https://aistudio.google.com/docs/terms) Users in the EEA, Switzerland and the UK get the paid data-use terms even on free services (same page).
- **What counts as Gemini paid:** only calls through a Cloud project with an active billing account. [Source](https://aistudio.google.com/docs/terms) A key from an unbilled project falls under the free terms.
- **OpenAI safety exception:** for "a limited subset" of API customers without modified retention or a sales contact, OpenAI may use API content to train safety classifiers, with no opt-in. [Source](https://help.openai.com/en/articles/10306912-sharing-feedback-evaluation-and-fine-tuning-data-and-api-inputs-and-outputs-with-openai) How accounts are selected is unverified.
- **OpenAI free daily tokens:** some accounts are offered these in return for sharing data for model improvement. It is opt-in, and OpenAI asks users not to share sensitive data. [Source](https://help.openai.com/en/articles/10306912-sharing-feedback-evaluation-and-fine-tuning-data-and-api-inputs-and-outputs-with-openai)

### Default storage beyond abuse logs

| Provider | Default | How to reduce it | Source |
| --- | --- | --- | --- |
| OpenAI | The Responses API stores responses for at least 30 days | Send `store=False` | [your data](https://developers.openai.com/api/docs/guides/your-data) |
| Google | New projects (from 2026-10-26) log requests, for 55 days by default | Send `store=False`, turn logging off, or shorten to 7 days | [logs](https://aistudio.google.com/docs/logs-datasets), [policy](https://aistudio.google.com/docs/logs-policy) |
| Anthropic | Prompts and outputs are not kept as feature data for ordinary calls; the 30-day policy above still applies | No setting needed | [retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention) |

These settings do not remove the abuse-monitoring logs.

Batch jobs store more. Anthropic keeps batch data for up to 29 days, and you can delete it sooner. [Source](https://platform.claude.com/docs/en/build-with-claude/batch-processing) OpenAI batch output files expire after 30 days by default. [Source](https://developers.openai.com/api/docs/guides/batch) OpenAI lists batch application state as kept until deleted. [Source](https://developers.openai.com/api/docs/guides/your-data)

### Terms on personal use

- **Anthropic:** the commercial terms say the services "are not for consumer use". [Source](https://www.anthropic.com/legal/commercial-terms)
- **Google:** the API is for developers building "for professional or business purposes, not for consumer use", and users must be 18 or over. [Source](https://aistudio.google.com/docs/terms)
- **OpenAI:** the services agreement covers "businesses and developers". [Source](https://openai.com/policies/services-agreement/)

**Update, 2026-12-24:** Anthropic's help centre says individuals and hobbyists may use the Claude API, under the commercial terms. [Source](https://support.claude.com/en/articles/8987200-can-i-use-the-claude-api-for-individual-use) OpenAI's agreement covers developers but does not expressly address an individual's own tool. Google's position on a single-user tool is still unverified.

## 4. Prepaid credit and spending limits

| | Anthropic | OpenAI | Google |
| --- | --- | --- | --- |
| Free use | [None, and no free starting credit](https://platform.claude.com/docs/en/about-claude/pricing) | [Free usage tier exists](https://developers.openai.com/api/docs/guides/rate-limits), but [not for `gpt-6-luna`](https://developers.openai.com/api/docs/models/gpt-6-luna) | [Yes, for selected models](https://aistudio.google.com/docs/pricing), under the free data terms |
| Minimum purchase | [$5](https://platform.claude.com/docs/en/about-claude/pricing) | [$5 (default is $10)](https://help.openai.com/en/articles/8264644-setting-up-and-managing-prepaid-api-billing) | [Usually $5; may be higher for some accounts](https://aistudio.google.com/docs/billing) |
| Credit expiry | [1 year, non-refundable](https://support.claude.com/en/articles/8977456-how-do-i-pay-for-my-claude-api-usage) | [1 year (180 days for Japan purchases after 2026-11-13), generally non-refundable](https://help.openai.com/en/articles/8264644-setting-up-and-managing-prepaid-api-billing) | [12 months, generally non-refundable](https://aistudio.google.com/docs/billing) |
| Automatic top-up | [Optional](https://support.claude.com/en/articles/8977456-how-do-i-pay-for-my-claude-api-usage) | [**On by default during setup**; can be turned off](https://help.openai.com/en/articles/8264644-setting-up-and-managing-prepaid-api-billing) | [Optional](https://aistudio.google.com/docs/billing) |
| Monthly limit you set | [Organisation or workspace; requests then fail](https://platform.claude.com/docs/en/api/rate-limits) | [Organisation, project or key; turn on "Enforce a hard limit"](https://developers.openai.com/api/docs/guides/spend-limits) | [Project cap, labelled experimental](https://aistudio.google.com/docs/billing) |
| Can it overshoot? | Not stated for this limit; unverified | [Slightly](https://developers.openai.com/api/docs/guides/spend-limits) | [Yes, about a 10-minute delay; batch jobs can exceed it](https://aistudio.google.com/docs/billing) |

- When prepaid credit runs out, calls stop on all three. OpenAI and Google both warn of a delay, so prepaid balance is not an exact cut-off. (Sources: billing pages in the table.)
- With automatic top-up off, exposure is roughly the credit bought plus any small overshoot. (Inference.)
- The $5 minimum is a purchase, not a monthly fee: at the costs below, $5 could last several months on the cheapest models. (Inference.)

## 5. Cost estimate

**All volumes here are assumptions, not measurements of the real inbox.**

| Assumed workload | Emails | Input tokens (1,000 each) | Output tokens (150 each) |
| --- | --- | --- | --- |
| Monthly use | 1,500 | 1.5M | 0.225M |
| One-off backfill | 5,000 | 5M | 0.75M |
| 20 eval runs x 150 emails | 3,000 | 3M | 0.45M |
| Everything in one month | 9,500 | 9.5M | 1.425M |

Formula: input millions x input price + output millions x output price.

Worked example, `claude-haiku-5-5` or `gpt-6-luna`:

- Monthly: 1.5 x $0.10 + 0.225 x $0.50 = $0.15 + $0.1125 = **$0.26**
- Backfill: 5 x $0.10 + 0.75 x $0.50 = $0.50 + $0.375 = **$0.88**
- Evals: 3 x $0.10 + 0.45 x $0.50 = $0.30 + $0.225 = **$0.53**

| Model | Monthly use | Backfill (one-off) | 20 eval runs | All in one month | All, at batch price |
| --- | --- | --- | --- | --- | --- |
| `claude-haiku-5-5` | $0.26 | $0.88 | $0.53 | $1.66 | $0.83 |
| `gpt-6-luna` | $0.26 | $0.88 | $0.53 | $1.66 | $0.83 |
| `gpt-5.6-luna` | $0.57 | $1.90 | $1.14 | $3.61 | $1.81 |
| `gemini-3.1-flash-lite` | $0.71 | $2.38 | $1.43 | $4.51 | $2.26 |
| `gemini-3.5-flash-lite` | $1.01 | $3.38 | $2.03 | $6.41 | $3.21 |
| `gpt-5.4-mini` | $2.14 | $7.13 | $4.28 | **$13.54** | $6.77 |
| `claude-haiku-4-5-20251001` | $2.63 | $8.75 | $5.25 | **$16.63** | $8.31 |
| `gemini-helium` | $3.94 | $13.13 | $7.88 | **$24.94** | **$12.47** |

Bold means over $10. Totals may differ by a cent from rounding.

### If the assumptions are too low

Stress case, also assumed: 1,300 input tokens and 1,000 output tokens per email, for example with thinking left on.

| Model | Monthly use | All in one month |
| --- | --- | --- |
| `claude-haiku-5-5`, `gpt-6-luna` | $0.95 | $5.99 |
| `gpt-5.6-luna` | $2.19 | **$13.87** |
| `gemini-3.1-flash-lite` | $2.74 | **$17.34** |
| `gemini-3.5-flash-lite` | $4.34 | **$27.46** |

Where a Gemini Flash-Lite or `gpt-5.6-luna` total goes over, the backfill and evals cause it, not monthly use. Spreading them over several months or batching them brings it down.

What could move the numbers:

- The same text produces different token counts per provider. Haiku 5.5 counts about 30% more than Haiku 4.5. [Source](https://platform.claude.com/docs/en/models/haiku-5-5/overview)
- Long HTML emails could far exceed 1,000 tokens unless cleaned and shortened first. The 1,000 must also cover the instructions, category definitions and schema.
- Retries, and any second call per email, add cost.
- Tax and currency conversion are not included.

## 6. Trade-offs for the decision

| Provider | In favour | Against |
| --- | --- | --- |
| Anthropic | Joint-lowest price; one-step Pydantic parsing; no storage setting to change; 30-day standard deletion | No free use; flagged content kept up to 2 years |
| OpenAI | Joint-lowest price; one-step Pydantic parsing; hard limit available per key | Must set `store=False`; automatic top-up starts on; safety-classifier exception |
| Google, paid | Free tier could serve the made-up demo inbox; confidence-scoring endpoint | 2.5 to 5 times the token price of the two above; 55-day retention; logging on for new projects; spend cap is experimental |
| Google, free | No cost | Terms rule out personal information, so unsuitable for real email |

Price differences at this volume are under $1 a month for normal use among the cheapest model from each provider, so accuracy on the eval set, data terms and ease of learning may matter more. (Inference.)

## Unverified

- **Accuracy:** no provider was tested on this task. Only the eval set can show it.
- **Real volumes:** emails per month, tokens per email and mailbox size are assumed.
- **Gemini free-tier rate limits:** Google shows these in [AI Studio after sign-in](https://aistudio.google.com/docs/rate-limits), so exact figures were not checked.
- **Gemini free-tier retention** for data used to improve products.
- **Anthropic human review** for an ordinary account. The conditions quoted come from a page about an audit feature for eligible customers; no general statement for standard API accounts was found.
- **Which OpenAI accounts** fall under the safety-classifier exception.
- **Whether a personal single-user tool** counts as "consumer use" under the Google terms.
- **Anthropic spend-limit overshoot,** and whether prepaid balance can go negative there.
- **Account-specific details:** country availability, local tax, and any higher first purchase. No accounts were created.

Checked on 2026-12-24: the latest `anthropic`, `openai`, `google-genai` and `pydantic` packages all list Python 3.14 support on [PyPI](https://pypi.org/). They were not installed or run.
