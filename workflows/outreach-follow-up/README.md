# Outreach Follow-Up

**Status:** Production · **Workflow:** 54 nodes

Finds unanswered business-development outreach and prepares follow-up drafts for human approval.

## Inputs and outputs

- **Inputs:** Sent email and conversation history
- **Outputs:** Outlook drafts in existing threads and a weekly digest

## How it works

1. Collect recent sent messages and identify eligible unanswered threads using explicit filters.
2. Use a locally hosted model to determine whether the conversation still requires follow-up.
3. Apply approved message templates and duplicate checks.
4. Create drafts in the original Outlook threads and send a weekly digest; people send the messages themselves.

```mermaid
flowchart TD
  A[Sent email] --> B[Filter and check replies]
  B --> C[Local model classification]
  C --> D[Approved templates and duplicate checks]
  D --> E[Outlook drafts]
  E --> F[Weekly digest]
```

## Workflow definition

[View the sanitized n8n JSON export](workflow.json). This is a private review snapshot, not a runnable demo.
