# Workflow Hub

**Status:** Production / supporting tool · **Workflow:** 3 nodes

Provides a stable entry point for team members to access workflow forms without navigating the n8n editor.

## Inputs and outputs

- **Inputs:** Internal link
- **Outputs:** A shared page linking to workflow forms

## How it works

1. Receive a request at a stable webhook path.
2. Return the shared HTML navigation page.
3. Use stable form routes so team members can continue accessing workflows across version changes.

```mermaid
flowchart LR
  A[Team member] --> B[Workflow Hub]
  B --> C[Cost calculator form]
  B --> D[Quote comparison form]
```

## Workflow definition

[View the sanitized n8n JSON export](workflow.json). This is a private review snapshot, not a runnable demo.

## Screenshots

![Internal hub landing page: product-line navigation.](screenshots/product-lines.png)

*Internal hub landing page: product-line navigation.*

![Insurance workflow menu: direct access to the two form-based tools.](screenshots/insurance-workflows.png)

*Insurance workflow menu: direct access to the two form-based tools.*
