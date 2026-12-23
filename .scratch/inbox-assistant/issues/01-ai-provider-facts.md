# AI provider facts

Type: research
Status: resolved

## Question

Which paid LLM APIs could classify and extract from personal email for under $10 a month? Compare current prices of small models, structured output support in Python, data retention and training terms, and spending limits. State the email volume assumed.

## Answer

Yes: Anthropic, OpenAI and Google each have a small model that fits the $10 budget. At assumed volumes, the cheapest cost about $0.26 a month (`claude-haiku-5-5`, `gpt-6-luna`) or $0.71 (`gemini-3.1-flash-lite`).

- All three support Pydantic schemas in Python.
- Paid APIs do not train general models on the data by default. The Gemini free tier does, so it must not receive real email.
- Usual minimum purchase is $5. Turn off automatic top-up and set a monthly limit.
- Still open for "Choose the AI provider and model": accuracy on this task, whether the Anthropic and Google "not for consumer use" terms affect a personal tool, and Python 3.14 support.

Full findings and sources: [ai-provider-facts.md](../research/ai-provider-facts.md)
