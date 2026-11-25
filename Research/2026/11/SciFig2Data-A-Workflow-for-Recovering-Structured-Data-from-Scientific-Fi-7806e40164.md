---
title: "SciFig2Data: A Workflow for Recovering Structured Data from Scientific Figures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31787"
tags: ["SciFig2Data", "图表数据提取", "MLLM"]
---

# SciFig2Data: A Workflow for Recovering Structured Data from Scientific Figures

SciFig2Data工作流从科学图表恢复结构化数据，在两批生物医学文献中重建710个表格。

[阅读原文](https://arxiv.org/abs/2611.31787)

## 内容

arXiv:2611.31787v1 Announce Type: new
Abstract: Scientific measurements reported in scholarly articles are often embedded in compound figures rather than available as machine-readable data. Recovering these measurements at literature scale requires an integrated workflow for figure localization, panel decomposition, chart identification, numerical reconstruction, and experimental context association. We present \textit{SciFig2Data}, an automated, high-throughput workflow for harvesting structured experimental data from scientific PDF repositories. The system integrates multi-scale document element detection, adaptive compound figure decomposition, two-stage OCR-based semantic filtering, Swin-based chart classification, and instruction-guided multimodal large language model (MLLM) reconstruction. It further incorporates directory-level batch execution, caching, and structured logging to support large-scale processing. We demonstrate the workflow on two biomedical literature corpora comprising 605 toxicology and pharmacology articles and 551 lipid nanoparticle (LNP) articles. The pipeline successfully reconstructed 468 and 242 tabular outputs from the respective corpora, illustrating its practical applicability to literature-scale scientific data harvesting. By associating reconstructed measurements with caption-derived experimental metadata, SciFig2Data provides a workflow for transforming graphical evidence in scholarly publications into structured, context-enriched data records for downstream AI4Science applications.
