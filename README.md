# Applied AI Workflows

I build AI-enabled systems for small businesses, with an emphasis on understanding how teams work, using explicit automation for repeatable decisions, and applying AI where interpretation or reasoning is needed. My work combines n8n orchestration, API integration, structured model outputs, custom code, validation and human-friendly interfaces.

## Featured case study

[Insurance quote analysis: from hours to minutes](case-studies/insurance-automation.md) — two compatible workflows used on six live deals, reducing combined preparation and review from 3.5–4.5 hours to around 20 minutes (author-reported).

## Workflows

| Workflow | Status | What it does |
| --- | --- | --- |
| [Insurance Cost Calculator](workflows/insurance-cost-calculator/README.md) | Production | Turns carrier quotes into an internal Excel cost model, with source-backed extraction and dynamic human review. |
| [Insurance Quote Comparison](workflows/insurance-quote-comparison/README.md) | Production | Produces a client-facing comparison of insurance offers using the verified internal cost model and carrier language. |
| [Conversation Follow-Up](workflows/conversation-follow-up/README.md) | Shadow testing / in development | Identifies outstanding commitments across email conversations using reusable automation and configurable business rules. |
| [Meeting Summaries & Action Items](workflows/meeting-summaries/README.md) | Production | Converts internal Teams meetings into summaries, outstanding items and personalized Microsoft Planner tasks. |
| [Outreach Follow-Up](workflows/outreach-follow-up/README.md) | Production | Finds unanswered business-development outreach and prepares follow-up drafts for human approval. |
| [Workflow Hub](workflows/workflow-hub/README.md) | Production / supporting tool | Provides a stable entry point for team members to access workflow forms without navigating the n8n editor. |
| [Local Model Manager](workflows/local-model-manager/README.md) | Supporting utility | Provides an operator interface for checking installed and loaded local models and requesting new model downloads. |

## My approach

I learn the workstream, map its decisions with the team, build in pilot mode, test against real requirements and deploy with team approval. I continue monitoring and improving production workflows. My earlier experiments with Markdown-based AI skills and selective context routing informed my shift toward explicit workflows for repeatable processes.

## About this repository

This is a private portfolio draft. This portfolio documents the architecture, implementation decisions, user interfaces and results without distributing employer-owned workflow JSON, proprietary code, prompts or production configuration. Employee-facing form and hub screenshots are intended for inclusion; workflow-canvas screenshots are intentionally omitted. The hub screenshots contain employer branding and require approval before public sharing. Employer authorization and a separate publication review are required before making any part of this repository public.

[View the employee-facing workflow hub](workflows/workflow-hub/README.md)
