# Meeting Summaries & Action Items

**Status:** Production · **Workflow:** 66 nodes

Converts internal Teams meetings into summaries, outstanding items and personalized Microsoft Planner tasks.

## Inputs and outputs

- **Inputs:** Internal meeting transcripts and attendance information
- **Outputs:** Meeting summaries and per-person action checklists in Planner

## How it works

1. Discover completed meetings and wait for transcript readiness.
2. Use explicit internal-only filtering, deduplication and processing state.
3. Combine transcript segments and extract a summary, outstanding external items and individual commitments with narrow LLM calls.
4. Validate and format individual tasks, then deliver them through Planner.
5. Track execution status and provide retry and re-run paths.

```mermaid
flowchart TD
  A[Discover meetings] --> B[Check readiness and internal-only gate]
  B --> C[Combine transcripts]
  C --> D[LLM summary and commitments]
  D --> E[Format per-person action items]
  E --> F[Microsoft Planner]
  F --> G[Record completion]
```

## Engineering deep dive

### Process meetings only when the inputs are ready

A scheduled workflow discovers transcripts across team organizers, groups multiple transcript files belonging to the same meeting, and waits for sufficient transcript coverage or a completion timeout. It uses attendance records to determine participants. An explicit internal-only gate skips meetings with external attendees rather than relying on an LLM to identify sensitive conversations.

### Three focused AI tasks

After joining and cleaning transcript segments, the workflow uses separate model calls to produce a shared summary, identify what the team is waiting on from outside parties, and extract individual commitments. Commitment extraction runs once per attendee, with a structured task-and-context schema, so the model concentrates on one person's responsibilities at a time. Code enforces formatting and checklist limits.

### Meet people inside their existing tools

The workflow creates a personalized Microsoft Planner task for each eligible recipient, containing shared context and only their own commitments as a checklist. Business-development items appear first; shared waiting-on items remain visible. People do not need to open a new AI tool or sift through an entire transcript to find their responsibilities.

### Persistent run state and recovery

An n8n Data Table tracks whether each meeting is processing, complete, skipped, failed or stalled. The workflow claims one meeting at a time, avoids processing previously handled meetings, and monitors abandoned claims. Errors generate operator notifications and a manual rerun form allows older meetings to be processed again. Planner operations use retries. These mechanisms make failures visible and recoverable rather than silently losing meeting records.

