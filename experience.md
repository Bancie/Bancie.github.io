---
layout: default
title: Experience
nav: about
section: experience
show_section_nav: true
permalink: /experience/
---

## Experience

<h3>Data Engineer - VinFast (Dataloop - VinFast ADAS)</h3>

<img class="entry-media" src="{{ '/assets/images/vinfast_logo.png' | relative_url }}" alt="VinFast" />

_9/2026 - 12/2026 · Internship · Technopark Tower, Hanoi, Vietnam_

- Led the team building **GDP**, a guideline-grounded prompt-optimization and evaluation harness for SAM 3 segmentation pre-labeling on `nuImages`, owning the Prompt Engine and Orchestrator (guideline RAG via `doc-rag`/Qwen3-Embedding, Qwen2.5-7B on vLLM/Modal, Pydantic v2/CLIP guardrails, deterministic `--offline` loop).
- Built leakage-safe log-grouped `opt/val/test` splits with `pycocotools` binary IoU evaluation; deployed SAM 3 inference and a FastAPI/Modal + React/TypeScript demo with rate limiting and daily GPU cost caps.
- Audited perception data quality on CVAT for autonomous driving and robotaxi across 11 defect codes, proposed coordinate pinning for missing-object (`M`) defects, and piloted a Track ID-level parallel rolling QC workflow.
- Built a privacy-preserving Python, marimo, Polars, and scikit-learn pipeline for QC state normalization and stratified rework sampling (anonymized counts only).
- Automated daily QC reporting with a Python (`openpyxl`) note-to-matrix parser and automated timing and deduplication triggers.

<h3>AI Researcher - <a href="http://imacs.hcmut.edu.vn">Institute of Mathematical and Computational Sciences (IMACS)</a></h3>

<img class="entry-media" src="{{ '/assets/images/imacs_logo.png' | relative_url }}" alt="IMACS" />

_12/2025 - 4/2026 · Internship · HCMUT, Ho Chi Minh, Vietnam_

Retrained and evaluated the public DenseUAV cross-view geo-localization baseline (drone-to-satellite image retrieval) for GPS-denied UAV positioning.

- Trained a ViT-S/16 (`timm`) baseline for 120 epochs on DenseUAV (2,256 location classes) with cross-entropy, weighted soft-triplet, and KL losses; reached SDM@1 of 0.865 on the test set.
- Ported training and feature extraction to Modal cloud GPUs, adding Weights & Biases logging, best-checkpoint saving, and a real-time query-to-gallery retrieval script.
- Evaluation: Excellent. Supervisor: M.Sc. Nguyễn Văn Gia Thịnh.
- [W&B Report](https://api.wandb.ai/links/chibangn1-https-bancie-github-io-tilearn-/vzm3yho2) (train/val loss); [Hugging Face](https://huggingface.co/Bancie/UAV-Self-Positioning-23M-ZCN) (checkpoint); [GitHub](https://github.com/Bancie/denseUAV_baseline) (baseline code).
