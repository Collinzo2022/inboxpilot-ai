# Accuracy measurement and target

Type: grilling
Status: resolved
Blocked by: 03

## Question

How is the labelled email set built, which metrics are used, what baseline must the AI beat, and what score is good enough for v1? Which mistakes matter most, such as a missed interview invite?

## Comments

From "Gmail access facts": the AI Tools Addendum bars using Gmail data for "evaluation dataset building". Decide whether the labelled set should be entirely made up. See [the findings](../research/gmail-access-facts.md).

From "Category rules": the tie-break order ranks which mistakes hurt most, starting with missed application updates.

From "Job details to extract": also measure extraction, counting made-up details and wrongly linked emails as separate mistakes.

From "Choose the AI provider and model": missing this target is what triggers trying the runner-up model, GPT-6 Luna. Include some emails longer than the 6,000-character limit.

## Answer

The AI is tested on 150 made-up emails and must meet every pass mark below in the worst of three runs.

### Test emails

- **All made up**, with invented people and companies, so the set can be public and stays clear of Google's "evaluation dataset building" rule. No real email is used as a starting point.
- **Who does what:** Collins lists the scenarios, an AI drafts the emails, and Collins edits them and sets every correct answer. A model from a different company than the one being tested drafts at least half.
- **Two sets, same mix:** 50 practice emails for improving the instructions, and 100 final-test emails run only when the work seems finished. All emails about one application stay in the same set.
- **Hard cases** make up at least a third: category ties, vague rejections, missing details, messy forwarded text, and some emails over the 6,000-character limit. Include emails that belong to one application, and near-matches that must not be linked.

| Category | Practice | Final test | Total |
|---|---|---|---|
| Application update | 17 | 34 | 51 |
| Job opening | 10 | 20 | 30 |
| Job alert | 5 | 10 | 15 |
| Subscription | 5 | 10 | 15 |
| Newsletter | 5 | 10 | 15 |
| Other | 8 | 16 | 24 |

### Baseline

Keyword rules that Collins writes in Python before looking at the test emails, and does not tune on them.

### Pass marks: sorting

| Check | Pass mark |
|---|---|
| Overall | At least 90 of 100 in the right category |
| Missed application updates | At most 1 of 34 |
| Missed interview invites, assessments or offers | None |
| Other emails wrongly sorted as application updates | At most 3 of 66 |
| Compared with the baseline | At least 10 points better overall, and no more missed application updates |

### Pass marks: details and linking

Each detail is marked right, missing, wrong, or made up. Dates, statuses and links must match exactly; names, titles and places may differ in capitals, spacing or punctuation. If a job email is sorted as something else, its details count as missing.

| Check | Pass mark |
|---|---|
| Details the email states | At least 90% right |
| Details the email states, but the AI gets wrong | At most 3% |
| Made-up details | At most 1 in the whole set, and never a date, deadline, status or link |
| Emails linked to the wrong application | None |
| Emails that belong together | At least 80% linked or shown as a possible match |

### Reporting

- Run the final test three times. Report the average and the worst run; the worst must pass.
- Report each category separately, because the mix does not match a real inbox. Give counts as well as percentages.
- The pass marks are judgement calls, and the set is small: even with no misses in 34, the true miss rate could be as high as about 8%.
- If a final-test result leads to changes, say so, and add fresh emails before claiming a new score.

### If the target is missed

1. Improve the instructions on the practice emails, for up to three rounds of changes.
2. If Claude Haiku 5.5 still misses on practice, try GPT-6 Luna on the same emails and take the better model to the final test.
3. If Haiku reaches the final test and fails, give GPT-6 Luna one attempt, without tuning on the final emails.
4. If nothing passes, stop. Publish the real scores and what went wrong, and describe v1 as an aid that doesn't replace checking Gmail.

### Check on the real inbox

Once, Collins looks through the 100 most recent emails in the dashboard and writes down only two counts: emails sorted wrongly, and application updates missed. No email content is saved or added to the test set. New kinds of mistake become invented practice emails. There is no pass mark, but more than one missed application update must be investigated before relying on the tool. It is reported separately from the test score. Whether Google's rule covers even these counts is unverified.
