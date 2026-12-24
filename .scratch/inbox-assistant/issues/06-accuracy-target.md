# Accuracy measurement and target

Type: grilling
Status: open
Blocked by: 03

## Question

How is the labelled email set built, which metrics are used, what baseline must the AI beat, and what score is good enough for v1? Which mistakes matter most, such as a missed interview invite?

## Comments

From "Gmail access facts": the AI Tools Addendum bars using Gmail data for "evaluation dataset building". Decide whether the labelled set should be entirely made up. See [the findings](../research/gmail-access-facts.md).

From "Category rules": the tie-break order ranks which mistakes hurt most, starting with missed application updates.

From "Job details to extract": also measure extraction, counting made-up details and wrongly linked emails as separate mistakes.

From "Choose the AI provider and model": missing this target is what triggers trying the runner-up model, GPT-6 Luna. Include some emails longer than the 6,000-character limit.
