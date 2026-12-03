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

## Engineering deep dive

### Incremental updates instead of rebuilding every deal

The workflow resolves a deal from its name, locates the latest available quote for each carrier, and selects one of three modes: create a workbook, update a previously generated workbook, or convert a legacy manually built workbook. A hidden builder-state sheet records the source document behind each carrier column. On subsequent runs, code distinguishes new, changed, unchanged and missing quotes; existing carrier data is preserved rather than silently discarded.

### Evidence-backed extraction and bounded AI

The first pass uses label-anchored patterns and table-heading order to extract financial terms, retaining the corresponding source snippets. When fields are missing or ambiguous, a narrow structured LLM request asks for only those terms and their verbatim supporting quotes. Code accepts an AI-suggested number only when both the quoted passage and number can be located in the source. Unverified values become questions for the broker rather than guesses. Scanned PDFs are detected and flagged, not treated as successfully extracted documents.

### A form that adapts to the deal

The initial form asks for the project name. Subsequent pages are generated from the actual quotes, workbook state and previous answers: the user can confirm proposed updates, resolve missing terms, choose among options and configure limits. Extra pages appear only when needed. Invalid answers return the user to the relevant page with prior selections preserved. This lets nontechnical teammates control a complex workflow without opening n8n.

### Workbook integrity and traceability

Financial calculations and workbook write plans are explicit code and spreadsheet formulas, not model-generated arithmetic. The workflow preserves formulas in existing cells, recalculates the workbook, reads the result back and checks for missing values and spreadsheet errors. A freshness guard prevents a rapid rerun from using stale workbook data. Each run records its source documents, intermediate extraction, setup, write plan and verification results. The final page summarizes changes and flags items for review.

The output is verified using the same parser that powers the downstream quote comparison workflow. This is a producer–consumer compatibility check, not just a check that an Excel file exists.


## Screenshots

![Initial form: enter the deal name to create or update the cost calculation.](screenshots/entry-form.png)

*Initial form: enter the deal name to create or update the cost calculation.*

## Business impact

This workflow is part of the [combined insurance case study](../../case-studies/insurance-automation.md). The author reports both tools were used on six live deals, reducing combined preparation and review from 3.5–4.5 hours to around 20 minutes per deal.
