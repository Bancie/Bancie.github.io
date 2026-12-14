---
layout: default
title: Open source
nav: about
section: volunteers
show_section_nav: true
permalink: /volunteers/
---

## Open-source & datasets

<h3><a href="https://github.com/blazickjp/arxiv-mcp-server">ArXiv MCP Server</a></h3>

<img class="entry-media" src="{{ '/assets/images/arxiv_logo.jpg' | relative_url }}" alt="arXiv" />

*4/2026 – 5/2026*

Open-source contribution to `blazickjp/arxiv-mcp-server` (3.3k GitHub stars), an MCP server for searching and reading arXiv papers.

- Fixed truncated PDF downloads on larger papers by streaming `pdf_url` with `httpx` in 256 KiB chunks with status checks, longer read timeouts, and unit tests (merged [PR #99](https://github.com/blazickjp/arxiv-mcp-server/pull/99); [issue #98](https://github.com/blazickjp/arxiv-mcp-server/issues/98)).
- [GitHub](https://github.com/blazickjp/arxiv-mcp-server)

<h3>Reading Performance Dataset</h3>

<img class="entry-media" src="{{ '/assets/images/reading_per.png' | relative_url }}" alt="Reading Performance Dataset" />

*12/2025*

Public personal reading-session dataset with demographic and contextual factors.

- Published a 118-row, 21-feature tabular dataset (focus, fatigue, mood, device, location, comprehension) with a documented schema on Kaggle and Hugging Face (MIT, parquet, DOI 10.57967/hf/7416).
- Reached 44 upvotes, 1,720+ downloads, 6,350+ views, and 7 public notebooks on Kaggle (Usability 10.00).
- [Kaggle](https://www.kaggle.com/datasets/chibangng/reading-performance) · [Hugging Face](https://huggingface.co/datasets/Bancie/Reading-Dataset)
