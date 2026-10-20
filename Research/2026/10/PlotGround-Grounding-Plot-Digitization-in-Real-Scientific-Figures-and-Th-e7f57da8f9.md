---
title: "PlotGround: Grounding Plot Digitization in Real Scientific Figures and Their Source Data"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.06825"
tags: ["PlotGround", "图表数字化", "bioRxiv"]
---

# PlotGround: Grounding Plot Digitization in Real Scientific Figures and Their Source Data

提出PlotGround从真实论文图表与作者源数据构建基准，最佳模型在±5%容差下准确率87.5%。

[阅读原文](https://arxiv.org/abs/2610.06825)

## 内容

arXiv:2610.06825v2 Announce Type: replace
Abstract: Scientific figures often encode quantitative results that are not readily available in machine-readable form, making accurate plot digitization important for verifying and reusing published findings. Yet it remains unclear how accurately current models recover plotted values from real scientific figures, as existing benchmarks rely largely on synthetic charts or cover only a limited range of chart types. We introduce PlotGround, an automated pipeline for building plot digitization benchmarks from real scientific figures and their author-released source data. PlotGround maps figures to source tables, identifies reconstructable panels, and generates quantitative questions with source-grounded reference values. We use PlotGround to construct PlotGround-1k, a human-verified benchmark of 1,119 questions from 1,066 bioRxiv preprints. Across sixteen multimodal models, the best reaches 87.5% accuracy at a $\pm 5\%$ relative-error tolerance. Tightening the tolerance to $\pm 2\%$ lowers every model's accuracy by 11-24 percentage points, revealing a gap between approximate visual reading and precise quantitative recovery. PlotGround's paired figure-source structure lets us compare how accurately the same values are recovered from figures and from source tables. Providing source tables instead of figures raises a coding agent's accuracy from 90.0% to 97.4% while cutting cost by 72%.
