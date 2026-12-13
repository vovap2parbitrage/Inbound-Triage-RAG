# 0002. Jurisdiction and languages

## Context
The system answers questions from a knowledge base, and tax rules differ
between countries. To build the knowledge base and test data, we must know
which rules and languages the system handles.

## Decision
The jurisdiction is Ukraine. We will classify only emails written in Ukrainian
or English. Emails in other languages are not classified and go to manual
review.

## Consequences
- The knowledge base is built from Ukrainian tax documents.
- We need a multilingual embedding model, because an English question may need a Ukrainian passage.
- We need test data in both languages and must report results for each.
- The system cannot answer questions about other countries' tax rules.
- Emails in other languages create manual work.
