# Local Model Manager

**Status:** Supporting utility · **Workflow:** 9 nodes

Provides an operator interface for checking installed and loaded local models and requesting new model downloads.

## Inputs and outputs

- **Inputs:** Manual trigger and model selection
- **Outputs:** Installed and running model lists; optional model pull

## How it works

1. Query the local Ollama API for version and installed models.
2. List loaded models and present readable results.
3. Optionally request a model download.

```mermaid
flowchart LR
  A[Manual trigger] --> B[Ollama status and model lists]
  B --> C[Optional model pull]
```

## Workflow definition

[View the sanitized n8n JSON export](workflow.json). This is a private review snapshot, not a runnable demo.
