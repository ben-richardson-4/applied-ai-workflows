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

## Engineering deep dive

### Filter before calling a model

The scheduled workflow reviews sent mail, groups messages by conversation, checks for replies since the most recent outreach, and filters out internal, recent or irrelevant messages. It retrieves message histories in batches and cleans quoted history and signatures before classification.

### Understand whether a conversation is actually open

A locally hosted open-weight model classifies the conversation into structured states such as an open request, stalled scheduling, meeting arranged, declined, deferred or politely closed. Only eligible open states proceed. Explicit rules require the original sender to have sent the last message, cap unanswered nudges, exclude threads previously included in a digest and prioritize the oldest eligible conversations.

### Template-driven drafting in the original thread

Instead of allowing an LLM to freely generate customer-facing copy, the workflow selects from approved follow-up templates. It checks earlier messages for each template's fingerprint phrase to avoid repeating the same wording, personalizes the greeting and adds the sender's signature. Microsoft Graph creates a reply draft in the existing Outlook conversation. A weekly digest surfaces the selected threads and draft links, and processed thread IDs are recorded to prevent repeat digests.

The human reviews and sends the draft. The local model is used for interpreting conversation state, not writing outreach. This production workflow is the predecessor to the more general Conversation Follow-Up system.

