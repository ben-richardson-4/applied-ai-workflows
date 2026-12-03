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

## Engineering deep dive

### Persistent conversation memory

The Follow-Up Notebook is an n8n Data Table that maintains a row per thread and, when necessary, per independent conversational strand. It records the last message, participants, whose turn it is, owner, outstanding item, status and scheduled follow-up date. A separate last-run table supports incremental scanning. This is durable operational state, not merely context supplied to an LLM on each run.

A single email thread can contain more than one outstanding commitment. The workflow distinguishes those strands and checks participant overlap before associating a new model decision with an existing strand, defaulting to a new strand rather than taking over an unrelated one.

### A follow-up lifecycle, not a one-off reminder

The workflow loads open, waiting and excluded notebook records and reads the corresponding CRM activities. A new message can supersede a previous decision. Waiting records become eligible for reconsideration when their due date arrives, even without a new email. Rules use business-day offsets and can respect an explicitly promised date, with a grace period when the other party owes the response.

The intended end-to-end design is:

```mermaid
flowchart LR
  A[New or updated conversation] --> B[Evaluate obligation]
  B -->|Not yet due| C[WAITING]
  C -->|Due date arrives| B
  B -->|Due now| D[OPEN]
  D --> E[Outlook draft and CRM activity]
  E -->|Snooze| C
  E -->|Dismiss or delete| F[Excluded or closed]
  E -->|Person sends draft| G[Clear outstanding follow-up]
  G -->|New relevant message| A
```

The December 1 shadow export contains the notebook, status checks, waiting/due routing and proposed action records. The automatic creation of Outlook drafts and CRM activities, along with the full send-to-clear lifecycle, are the intended production behavior described by the author; they were not yet implemented in that snapshot. Users are intended to retain control through snoozing, dismissing or sending drafts. No message is sent autonomously.

### Configurable business policy

Editable Excel settings define interaction categories, follow-up thresholds, wait times, priorities, exclusions, decision questions and team ownership. Backend execution state remains in n8n tables. This separation makes the design adaptable to other businesses: changing follow-up policy does not require rewriting the orchestration. The current implementation focuses on business-development follow-ups; broader deal and administrative policies are part of the design.

### Layered inference and deterministic safeguards

Fixed rules screen out automated messages, calendar responses and irrelevant threads, and prevent internal side conversations from appearing in client-facing context. A decision-only model answers configurable multiple-choice questions for clear cases; code decides whether its responses are sufficient. Ambiguous, multi-strand or time-sensitive conversations go to a more capable LLM with a structured response schema. Code then checks participants, ownership, strand identity and dates. CRM contact context is retrieved directly rather than maintained in a duplicate contact database.

### Evaluation before deployment

The workflow is tested in slices using offline code harnesses and shadow runs against a pilot mailbox. Proposed actions are recorded in a review workbook instead of affecting live CRM or email. I compare decision-model and LLM answers side by side and have tested cloud and locally hosted models against the same conversations, including malformed structured responses and classification disagreements. Provider choice is configurable. The goal is to enable production actions only after the team has reviewed the decisions and agreed that the system meets its requirements.

