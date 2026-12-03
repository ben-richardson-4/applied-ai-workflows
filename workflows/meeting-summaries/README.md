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

## Workflow definition

[View the sanitized n8n JSON export](workflow.json). This is a private review snapshot, not a runnable demo.
