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

## Engineering deep dive

### Separate extraction from judgment

Rather than asking an LLM to summarize an entire carrier letter in one pass, I split the task into two stages. First, the model segments each letter into traceable items using the carrier's wording, preserving headings and section references. Code checks that items appear in the source, identifies duplicate items and flags uncovered text. Second, the model classifies each item into a report section or an explicit exclusion category, recording a rationale.

This makes each routing decision inspectable and reduces the risk that important language disappears during summarization.

### Protect the meaning of carrier language

An earlier paraphrasing approach lost a qualification in a carrier's wording. I changed the system to preserve source wording except for a small set of permitted edits. Code checks that all extracted items are accounted for, verifies section references and performs a word-level comparison. Deviations are surfaced for review, rather than assuming a well-formatted AI answer is correct. Uncertain items, missing carrier details and conflicting information trigger additional form pages with suggested answers.

### Assemble and validate the report without AI

Financial figures come from the internal cost workbook rather than being recalculated by the model. Code applies formatting and report rules, builds tables and conditional footnotes, and validates the resulting structured document against both a JSON Schema and cross-field business invariants. A schema can check shape, but business invariants check relationships between values and sections.

### A deterministic Word renderer

The workflow fills a familiar Word template using named bookmarks and document XML rather than asking an assistant to edit a document directly. It adjusts tables to the selected carriers and options and checks the rendered document for unresolved placeholders and unexpected table/section counts. It saves a versioned report rather than silently overwriting previous work, and provides a link to open the result in Word with a review list.

The broker remains responsible for the final client-facing report; nothing is sent automatically.


## Screenshots

![Initial form: enter the deal name and cover date to start the comparison report.](screenshots/entry-form.png)

*Initial form: enter the deal name and cover date to start the comparison report.*

## Business impact

This workflow is part of the [combined insurance case study](../../case-studies/insurance-automation.md). The author reports both tools were used on six live deals, reducing combined preparation and review from 3.5–4.5 hours to around 20 minutes per deal.
