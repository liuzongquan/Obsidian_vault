---
title: "POTATR: A Lightweight Image-to-Graph Model for Page-Level Table Extraction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.09788"
tags: ["POTATR", "表格抽取", "轻量模型"]
---

# POTATR: A Lightweight Image-to-Graph Model for Page-Level Table Extraction

提出29M参数的图像到图表格抽取模型POTATR，PubTables-v2单页基准GriTS_Con 0.964且比前沿MLLM快130倍。

[阅读原文](https://arxiv.org/abs/2606.09788)

## 内容

arXiv:2606.09788v2 Announce Type: replace
Abstract: Large-scale document processing requires contextually aware table extraction (TE) that is both accurate and efficient. Yet current approaches require billions of parameters, hundreds of autoregressive steps, or costly API inference. Motivated by this, we introduce the Page-Object Table Transformer (POTATR), a lightweight 29M parameter image-to-graph model that extends the Table Transformer (TATR) for contextualized page-level TE. POTATR outperforms all models tested on the PubTables-v2 Single Pages benchmark -- including frontier MLLMs -- achieving $\textrm{GriTS}\_\textrm{Con}$ of 0.964 while running over 130$\times$ faster at 300$\times$ lower cost. Further, POTATR's output is spatially grounded: every recognized element has a bounding box, enabling visual verification and geometric text assignment. As a result, POTATR performs unified page-level TE while composing with other models, enabling extension to scanned documents via external OCR and to full-document TE via techniques like cross-page merging. Code and models are available at https://github.com/kensho-technologies/POTATR.
