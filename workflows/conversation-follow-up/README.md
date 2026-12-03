# Conversation Follow-Up

**Status:** Shadow testing / in development · **Workflow:** 89 nodes

Identifies outstanding commitments across email conversations using reusable automation and configurable business rules.

## Inputs and outputs

- **Inputs:** Email conversations, CRM context, team configuration and follow-up rules
- **Outputs:** Shadow review log and tracked conversation state; drafts and CRM writes are planned

## How it works

1. Scan new messages across configured mailboxes and group threads using stable keys.
2. Filter irrelevant messages and apply explicit rules to determine basic conversation state.
3. Use a decision model for fixed-choice classification and escalate ambiguous or multi-part conversations to an LLM.
4. Validate model responses, determine ownership and calculate follow-up timing using editable rules for interaction categories.
5. Write proposed decisions to a shadow log for review; compare models and test logic before enabling production actions.

```mermaid
flowchart TD
  A[Email + CRM + settings] --> B[Rule-based filtering]
  B --> C[Decision model]
  C --> D{Needs deeper reasoning?}
  D -->|Yes| E[LLM structured response]
  D -->|No| F[Validate decisions]
  E --> F
  F --> G[Configurable owner and timing rules]
  G --> H[Shadow review log]
```

## Workflow definition

[View the sanitized n8n JSON export](workflow.json). This is a private review snapshot, not a runnable demo.
