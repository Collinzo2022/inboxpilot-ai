# Choose the AI provider and model

Type: grilling
Status: resolved
Blocked by: 01

## Question

Given the provider facts, which provider and model does v1 use, and how much of each email is sent?

## Answer

v1 starts with Anthropic's Claude Haiku 5.5 (`claude-haiku-5-5`).

- **Why:** it ties with GPT-6 Luna on price, its help centre expressly allows individual use, and there is no storage setting to change. It was a narrow choice, and accuracy on this task is untested.
- **One model first:** the AI call lives in one place in the code. GPT-6 Luna (`gpt-6-luna`) is the runner-up, tried only if Haiku misses the accuracy target.
- **Sent for each email:** sender, subject, date, and plain text up to about 6,000 characters. Attachments and images are never sent.
- **Links:** each web link is replaced by a label such as `[link 1]`. The code puts the real link back, so the AI cannot invent one.
- **Long emails:** if the text was cut, the dashboard marks the email "cut short".
- **Cost:** estimated under $1 a month for 1,500 emails, even if every email reached the limit. The volume is assumed, not measured.

Facts and sources: [ai-provider-facts.md](../research/ai-provider-facts.md)
