# InboxPilot AI

Sorts one job seeker's mailbox into categories and pulls out the details of job-related emails.

## Language

### Email categories

**Application update**:
A message about a role the job seeker has applied for or is already discussing with a recruiter: a confirmation, interview invite, suggested call, rejection, or offer.
_Avoid_: Feedback, employment feedback, response

**Job opening**:
An email about one specific role the job seeker has not yet responded to, including a recruiter making first contact.
_Avoid_: Job description, employment open, vacancy

**Job alert**:
An automated email listing several roles, usually from a job board.
_Avoid_: Job newsletter, job digest

**Subscription**:
An email about the status or billing of an ongoing plan: a renewal, trial ending, price change, failed payment, or receipt for that plan.
_Avoid_: Membership, billing email

**Newsletter**:
An email of regular content meant to be read, whoever sends it.
_Avoid_: Mailing list, digest

**Other**:
Any email that fits no other category, including adverts, one-off purchase receipts, security codes, and personal emails.
_Avoid_: Misc, uncategorised

### Tracking

**Application**:
One role at one company that the job seeker is pursuing, together with every email about it.
_Avoid_: Job, submission, lead

**Status**:
How far an application has got: in discussion, applied, assessment, interview, offer, or rejected.
_Avoid_: Stage, state

**Possible match**:
Two applications that may be the same one, kept separate because the emails don't make it certain.
_Avoid_: Duplicate

### Accuracy

**Missed application update**:
An application update that was sorted into any other category.
_Avoid_: False negative, lost email

**Made-up detail**:
A detail given for an email that does not state it. A detail the email states differently is wrong, not made up.
_Avoid_: Hallucination

**Practice set**:
The made-up emails used freely while improving the tool.
_Avoid_: Training set, dev set

**Final-test set**:
The made-up emails kept back to score the tool once the work seems finished.
_Avoid_: Holdout, validation set
