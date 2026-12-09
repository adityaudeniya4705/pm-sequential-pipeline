# Product Management Sequential Pipeline

> **Status:** Architecture & Build In Progress

A connected 3-stage multi-agent Product Management system transforming raw customer feedback into engineering-ready specs and constraint-aware simulated roadmaps.

## Pipeline Overview

| Stage | Project | Core Agents | Key Outputs |
| :--- | :--- | :--- | :--- |
| **Project 1** | **Feedback-to-PRD Agent** | `Ingester` -> `Clusterer` -> `Insight Synthesizer` -> `PRD Drafter` -> `Critic` (with clustering & final draft checkpoints) | `clusters.json`, `problem_statements.md`, `opportunity_briefs.md`, `draft_prd_sections/`, `source_citations.json` |
| **Project 2** | **Agentic Product Lifecycle Accelerator** | `PRD Refiner` -> `Research`, `Design Spec`, `Tech Spec` (parallel) -> `Backlog Generator` -> `Consistency Critic` | `final_prd.md`, `research_plan.md`, `design_spec.md`, `tech_spec.md`, `backlog.md`, `artifact_index.json` |
| **Project 3** | **Roadmap Prioritization & Simulation Agent** | `Scoring (RICE/WSJF)` -> `Constraint Checker` -> `What-If Simulator` -> `Explainer` -> `Final Reviewer` | `prioritized_roadmap.md`, `scoring_details.json`, `scenario_simulations.md`, `decision_log.md` |

## Architecture Principles

- **Orchestration:** Sequential + parallel agent graphs (LangGraph) with bounded Critic / Consistency loops and Human-in-the-Loop checkpoints.
- **Models & Tooling:** Google Gemini / Antigravity, OpenAI, Anthropic Claude, embeddings & vector store, and structured JSON/Markdown outputs.
- **Traceability:** Every problem statement and PRD requirement maps back to original feedback via `source_citations.json` and `artifact_index.json`.
