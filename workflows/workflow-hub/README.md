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

## Engineering deep dive

### A stable entry point for the whole team

The hub is a small internal web page served directly by n8n using a webhook and HTML response. It organizes available deal tools by product line and gives team members direct links to the appropriate forms. Stable custom form routes allow the active workflow implementation to change without requiring employees to learn a new link.

### Decouple the interface from workflow versions

The team can launch a workflow without opening the editor or knowing which version is active. During development, a new workflow can be tested separately; the active route can be handed to the approved version, with the previous version retained inactive for rollback. The hub itself requires no separate web hosting. Its value is accessibility and operational simplicity, not node count.

The screenshots below show the product-line menu and the insurance tool menu. Tax is another product-line category, not a claim of authorship over its workflows.


## Screenshots

![Internal hub landing page: product-line navigation.](screenshots/product-lines.png)

*Internal hub landing page: product-line navigation.*

![Insurance workflow menu: direct access to the two form-based tools.](screenshots/insurance-workflows.png)

*Insurance workflow menu: direct access to the two form-based tools.*
