---
layout: default
title: Projects
nav: projects
permalink: /projects/
---

## Projects

<h3>Team Lead - VinUniversity AI20K Build Phase</h3>

*09/2026 - 11/2026*

Vingroup 20,000 Applied AI Talent Program (Cohort 4A).

- Led the team building **GDP**, a guideline-grounded prompt-optimization and evaluation harness for SAM 3 segmentation pre-labeling on `nuImages`.
- Owned the Prompt Engine and Orchestrator: guideline RAG (`doc-rag`, Qwen3-Embedding), Qwen2.5-7B on vLLM/Modal, Pydantic v2/JSON Schema guardrails (CLIP token-budget checks), and a deterministic `--offline` test loop.
- Built leakage-safe log-grouped `opt/val/test` splits with `pycocotools` binary IoU evaluation; deployed SAM 3 inference and a FastAPI/Modal + React/TypeScript demo with rate limiting and daily GPU cost caps.

<h3><a href="https://github.com/Bancie/grok-bot-doc-rag">doc-rag</a></h3>

*10/2026, [GitHub](https://github.com/Bancie/grok-bot-doc-rag)*

CPU-only command-line retrieval tool for AI agents, returning PDF passages with page and section citations.

- Split each table-of-contents section into overlapping, page-tagged chunks with PyMuPDF, embedded them with Qwen3-Embedding-0.6B on CPU, and stored them in Chroma.
- Fused dense cosine and BM25 keyword rankings with reciprocal rank fusion, with a section filter and JSON output for citing agents; added hit@k and MRR evaluation and pytest tests.

<h3><a href="https://bancie.github.io/TiLearn/">TiLearn</a></h3>

<img class="entry-media" src="{{ '/assets/images/tilearncv.png' | relative_url }}" alt="TiLearn" />

*6/2024 - 5/2026, [PyPI](https://pypi.org/project/TiLearn/) · [GitHub](https://github.com/Bancie/TiLearn)*

Open-source Python library for single-machine job scheduling.

- Implemented weighted-shortest-processing-time (WSPT) and earliest-due-date (EDD) sequencing, p-factor computation with precedence constraints, and completion-time and lateness metrics.
- Built a CSV job-list pipeline that reads, sequences, and backs up job files; published v1.0.0 to PyPI (MIT) with a Docusaurus documentation site.
- Supervisors: Dr. Lê Minh Huy (VLU), Dr. Trần Thanh Hiệp (HCMUT)

<h3><a href="https://github.com/Bancie/LearningDB">LearningDB</a></h3>

<img class="entry-media" src="{{ '/assets/images/LearningDB_logo.png' | relative_url }}" alt="LearningDB" />

*6/2024 - 8/2026, [GitHub](https://github.com/Bancie/LearningDB)*

A personal activity-tracking app with a tool-calling LLM assistant that reads and updates records via FastAPI.

- Built a LangChain tool-calling orchestrator (FastAPI, Pydantic schemas) with 9 read and 5 write tools, Bayes analysis queries, and a 12-round tool-call cap per request.
- Enforced write guardrails: tool and table allowlists, write mode off by default, no delete tools, and two-step preview-and-confirm mutations using expiring HMAC-SHA256 tokens.
- Integrated OpenAI, Anthropic, and Ollama providers with a one-time Ollama fallback, persisting chat history, preferences, and masked audit logs in MySQL.
- Designed the MySQL schema and packaged the 5-service stack (MySQL, FastAPI API, orchestrator, chat UI, CRUD/import UI) into Docker Hub images via Docker Compose.

<h3><a href="https://github.com/Bancie/scheloc">ScheLoc</a></h3>

<img class="entry-media" src="{{ '/assets/images/scheloc.jpg' | relative_url }}" alt="ScheLoc" />

*9/2024 - 12/2025, [GitHub](https://github.com/Bancie/scheloc)*

Research notebooks on scheduling and facility location.

- Formulated p-median and plant-location integer programs in Google OR-Tools, with Python Dijkstra shortest-path and graph-visualization helpers for single-center problems.
- Prototyped road-network routing with OSMnx and GeoPandas on a Ho Chi Minh City district; wrote LaTeX study notes on location theory and scheduling.
- Discrete Optimization Research Group, Can Tho University, Vietnam
