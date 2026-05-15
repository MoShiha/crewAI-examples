# CrewAI Examples — New Features Summary

## Overview

This repository showcases practical examples of the [crewAI](https://github.com/crewAIInc/crewAI) framework, which orchestrates autonomous AI agents that collaborate to solve complex tasks. The examples demonstrate the framework's evolution from basic agent crews to sophisticated **Flows-based orchestration**.

---

## New Features

### 1. Flows Architecture

CrewAI Flows is the most significant addition — a structured, event-driven way to orchestrate multiple crews and tasks in a single pipeline.

**Key capabilities:**
- Multi-step orchestration with persistent state management
- Parallel execution of multiple crews using `@listen` decorators
- Conditional branching and iterative loops
- Human-in-the-loop decision making at any stage
- Integration with external services (Gmail, Trello, Slack)

**Examples in this repo:**
| Example | Description |
|---|---|
| `write_a_book_with_flows` | Parallel chapter writing with outline state shared across crews |
| `email_auto_responder_flow` | Gmail API integration; fetches emails and generates draft replies |
| `meeting_assistant_flow` | Extracts action items, creates Trello cards, sends Slack notifications |
| `lead-score-flow` | Lead scoring pipeline with CSV I/O and human review step |
| `self_evaluation_loop_flow` | Iterative feedback loop that refines output until quality threshold is met |

---

### 2. Knowledge Sources

CrewAI agents can now ingest structured and unstructured documents as knowledge bases for retrieval-augmented generation (RAG).

**Supported formats:**
- PDF documents
- Plain text files
- CSV, Excel, JSON
- Docling-supported document types

**Example:** `meta_quest_knowledge` — agents answer questions by querying a PDF knowledge source about Meta Quest hardware.

---

### 3. NVIDIA NIM Endpoint Integration

New examples demonstrate connecting crews to NVIDIA NIM inference endpoints, enabling use of models hosted on NVIDIA infrastructure or locally via NIM containers.

**Examples:** `nvidia_models/` directory contains:
- Introductory notebook for NIM API setup
- Marketing strategy crew running against NVIDIA-hosted models
- Local NIM deployment configuration

---

### 4. Multi-LLM Provider Support

The examples now cover a wider range of LLM providers beyond OpenAI:

| Provider | Example |
|---|---|
| OpenAI (GPT-4o) | All main examples |
| Azure OpenAI | `azure_model` |
| NVIDIA NIM | `nvidia_models` |
| Mistral / Together.ai / Anyscale | Configurable via environment variables |
| Local models (Ollama) | Referenced in several READMEs |

---

### 5. Modern Tooling: `uv` Package Manager

Newer examples have migrated from `pip`/`poetry` to `uv` for faster dependency resolution and reproducible environments. Projects use `crewai install` (backed by `uv`) and lock files (`uv.lock`) for deterministic installs.

---

### 6. Jupyter Notebook Examples

A new `Notebooks/` section provides interactive, step-by-step walkthroughs:
- `Notebooks/Flows/` — Landing page generator and simple QA crew as Flows
- `Notebooks/CrewAI Flows & Langgraph/` — Side-by-side comparison of Flows vs. LangGraph for a coding assistant and QA agent

---

## Recent Additions (by commit date)

| Date | Addition |
|---|---|
| April 2025 | State ID field added to flow state; dependency updates |
| January 2025 | `meta_quest_knowledge` — PDF knowledge source example |
| Late 2024 | NVIDIA NIM notebooks and local NIM support |
| Late 2024 | All five Flow-based examples added |
| Late 2024 | `crewai` bumped to `0.85.0` across all projects |

---

## Project Structure (standard template)

```
example_name/
├── README.md
├── .env.example
├── pyproject.toml
├── uv.lock
└── src/
    └── project_name/
        ├── config/
        │   ├── agents.yaml
        │   └── tasks.yaml
        ├── crews/
        ├── tools/
        └── main.py (or flow.py)
```

---

## Getting Started

```bash
# Install dependencies (uses uv under the hood)
crewai install

# Run a Flow-based example
crewai flow kickoff

# Run a standard crew
crewai run
```

Most examples require an `.env` file based on `.env.example` with API keys for the relevant LLM provider and any external services (Gmail, Trello, Slack, Serper).
