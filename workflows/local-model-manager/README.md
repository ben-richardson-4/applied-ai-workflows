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

## Engineering deep dive

The operator can inspect the local Ollama server from n8n without shell access to the host. The workflow queries the server version, installed model inventory (including model sizes) and currently loaded models, then formats the results into readable lists. An optional model pull requests a selected model download through the API.

This utility supports evaluating open-weight models and managing the inference environment used by the email workflows. It is an operational convenience rather than a separate AI product, and no quantified business impact is claimed.

