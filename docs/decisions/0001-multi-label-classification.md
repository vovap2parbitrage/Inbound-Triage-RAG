# 0001. Multi-label classification

## Context
The firm receives many emails, and each one must reach the right person.
One email can contain several requests, such as an invoice and a contract
question. With a single label, one of these requests would be lost.

## Decision
We will use multi-label classification. Each email gets one or more of these
labels: invoice, support request, contract question, recruiting, spam.
Spam cannot be combined with other labels. If the confidence for a label is
high enough, we route the email to the appropriate employee. If no label
reaches the threshold, a person reviews the email.

## Consequences
- One email can trigger several actions and reach several departments.
- We must measure precision and recall for each label.
- The dataset must include emails with more than one label.
- We must choose confidence thresholds and decide who replies when several departments receive the same email.
