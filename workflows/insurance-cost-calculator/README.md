# Insurance Cost Calculator

**Status:** Production · **Workflow:** 106 nodes

Turns carrier quotes into an internal Excel cost model, with source-backed extraction and dynamic human review.

## Inputs and outputs

- **Inputs:** Carrier quote PDFs and deal selection
- **Outputs:** Excel cost calculation workbook and change/review summary

## How it works

1. Resolve the deal and choose create, update or convert mode.
2. Extract financial terms using programmatic patterns; ask an LLM only for missing or ambiguous fields.
3. Verify the quoted evidence and values against the source text; ask users to resolve remaining gaps.
4. Generate deal-specific forms with conditional options and preserve answers on validation errors.
5. Apply calculation rules, populate Excel, recalculate and verify using the same parser as the comparison workflow.

```mermaid
flowchart TD
  A[Select deal] --> B[Read carrier quotes]
  B --> C[Programmatic extraction]
  C --> D{Missing or ambiguous terms?}
  D -->|Yes| E[LLM fallback]
  E --> F[Verify evidence]
  D -->|No| G[Dynamic review forms]
  F --> G
  G --> H[Calculate and write Excel]
  H --> I[Read back and validate]
```

## Workflow definition

[View the sanitized n8n JSON export](workflow.json). This is a private review snapshot, not a runnable demo.

## Screenshots

![Initial form: enter the deal name to create or update the cost calculation.](screenshots/entry-form.png)

*Initial form: enter the deal name to create or update the cost calculation.*

## Business impact

This workflow is part of the [combined insurance case study](../../case-studies/insurance-automation.md). The author reports both tools were used on six live deals, reducing combined preparation and review from 3.5–4.5 hours to around 20 minutes per deal.
