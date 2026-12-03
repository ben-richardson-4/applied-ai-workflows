# Insurance quote analysis: from hours to minutes

## Problem

Preparing internal cost models and client-facing comparisons from dense insurance carrier quotes required repetitive information extraction, translation between formats, careful interpretation, and application of established business rules.

## Solution

I learned the work firsthand by assisting on three deals, mapped the decision logic with colleagues, and developed two compatible workflows in n8n. They run independently at different deal stages and share a workbook-based data contract. The cost calculator verifies its output with the parser used by the comparison builder.

```mermaid
flowchart TD
  Q[Carrier quotes] --> C[Insurance Cost Calculator]
  C --> X[Excel cost model / Summary tab]
  X --> S[Insurance Quote Comparison]
  Q --> S
  S --> W[Word comparison report]
  W --> R[Broker review]
  H[Workflow Hub] --> C
  H --> S
```

AI handles missing-term extraction and complex carrier-language interpretation; code governs calculations, validation, source-wording checks and document rendering. Dynamic forms expose deal-specific choices and unresolved items to the team without requiring them to use the n8n editor.

## Results

| Metric | Reported outcome |
|---|---|
| Combined preparation and review before | 3.5–4.5 hours per deal |
| Combined preparation and review after | Approximately 20 minutes |
| Time reduction | Approximately 90–93% |
| Live deals using both workflows | 6 |
| Cost calculations | Correct on review across all six deals |
| Comparison reports | Minor edits needed; author estimates over 95% of information required no editing |

These figures are author-reported estimates from actual usage, not an independently audited benchmark. I tested both workflows in pilot mode before production deployment and continue weekly and quarterly reviews.

## Explore the workflows

- [Insurance Cost Calculator](../workflows/insurance-cost-calculator/README.md)
- [Insurance Quote Comparison](../workflows/insurance-quote-comparison/README.md)
- [Workflow Hub](../workflows/workflow-hub/README.md)
