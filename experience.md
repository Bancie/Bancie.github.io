---
layout: default
title: Experience
nav: about
section: experience
show_section_nav: true
permalink: /experience/
---

## Experience

<h3>Data QA/QC Engineer - VinFast (Dataloop - VinFast ADAS Project)</h3>

<img class="entry-media" src="{{ '/assets/images/vinfast_logo.png' | relative_url }}" alt="VinFast" />

_9/2026 - 12/2026 · Internship · Technopark Tower, Hanoi, Vietnam_

- Audited 2D/3D LiDAR cuboid annotations on CVAT for autonomous driving and robotaxi perception across 11 defect codes, filtering automated QA false positives and logging defects.
- Proposed 3D coordinate pinning for missing-object (`M`) defects to surface unlabeled objects missed by ID-only error matrices.
- Designed and piloted a Track ID-level rolling QC workflow, shifting from end-of-job checks to parallel multi-round review across LiDAR jobs.
- Built a privacy-preserving Python, marimo, Polars, and scikit-learn pipeline via Google Sheets API for QC state normalization and stratified rework sampling (anonymized counts only).
- Automated daily QC reporting with a Python (`openpyxl`) note-to-matrix parser and automated timing and deduplication triggers.

<h3>Data Scientist - <a href="http://imacs.hcmut.edu.vn">Institute of Mathematical and Computational Sciences (IMACS)</a></h3>

<img class="entry-media" src="{{ '/assets/images/imacs_logo.png' | relative_url }}" alt="IMACS" />

_12/2025 - 4/2026 · Internship · HCMUT, Ho Chi Minh, Vietnam_

Retrained and evaluated the public DenseUAV cross-view geo-localization baseline (drone-to-satellite image retrieval) for GPS-denied UAV positioning.

- Trained a ViT-S/16 (`timm`) baseline for 120 epochs on DenseUAV (2,256 location classes) with cross-entropy, weighted soft-triplet, and KL losses; reached SDM@1 of 0.865 on the test set.
- Ported training and feature extraction to Modal cloud GPUs, adding Weights & Biases logging, best-checkpoint saving, and a real-time query-to-gallery retrieval script.
- Evaluation: Excellent. Supervisor: M.Sc. Nguyễn Văn Gia Thịnh.
- [W&B Report](https://api.wandb.ai/links/chibangn1-https-bancie-github-io-tilearn-/vzm3yho2) (train/val loss); [Hugging Face](https://huggingface.co/Bancie/UAV-Self-Positioning-23M-ZCN) (checkpoint); [GitHub](https://github.com/Bancie/denseUAV_baseline) (baseline code).
