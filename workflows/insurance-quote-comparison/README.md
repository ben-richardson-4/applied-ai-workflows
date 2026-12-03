# Insurance Quote Comparison

**Status:** Production · **Workflow:** 103 nodes

Produces a client-facing comparison of insurance offers using the verified internal cost model and carrier language.

## Inputs and outputs

- **Inputs:** Carrier quote PDFs, cost workbook Summary tab and deal-specific options
- **Outputs:** Word comparison report for broker review

## How it works

1. Read the cost model with the shared parser and collect selected carrier and coverage options through dynamic forms.
2. Split source language into traceable items with an LLM, then classify those items into the appropriate report sections.
3. Check coverage, duplication and wording against the source; route uncertain items to a review form.
4. Assemble report data with deterministic rules, validate schema and cross-field invariants, and render the Word template.
5. Save the report and present a review list; the broker retains final approval.

```mermaid
flowchart TD
  A[Select deal and options] --> B[Read cost workbook and quotes]
  B --> C[LLM segmentation]
  C --> D[Check source coverage]
  D --> E[LLM classification]
  E --> F[Verify wording and placement]
  F --> G{Uncertain items?}
  G -->|Yes| H[Dynamic review form]
  G -->|No| I[Assemble report]
  H --> I
  I --> J[Validate and render Word]
```

## Workflow definition

[View the sanitized n8n JSON export](workflow.json). This is a private review snapshot, not a runnable demo.

## Screenshots

![Initial form: enter the deal name and cover date to start the comparison report.](screenshots/entry-form.png)

*Initial form: enter the deal name and cover date to start the comparison report.*

## Business impact

This workflow is part of the [combined insurance case study](../../case-studies/insurance-automation.md). The author reports both tools were used on six live deals, reducing combined preparation and review from 3.5–4.5 hours to around 20 minutes per deal.
