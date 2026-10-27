---
title: "Good Scores, Bad Data: A Metric for Multimodal Coherence"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.25924"
tags: ["MCS", "多模态一致性", "融合质量"]
---

# Good Scores, Bad Data: A Metric for Multimodal Coherence

提出多模态一致性分数MCS，可在不依赖下游任务的情况下检测多模态数据融合质量。

[阅读原文](https://arxiv.org/abs/2603.25924)

## 内容

arXiv:2603.25924v2 Announce Type: replace
Abstract: Multimodal AI systems are evaluated by downstream task accuracy, but high accuracy does not mean the underlying data is coherent. A model can score well on Visual Question Answering (VQA) while its inputs contradict each other. We introduce the Multimodal Coherence Score (MCS), a metric that evaluates fusion quality independent of any downstream model. MCS decomposes coherence into four dimensions, identity, spatial, semantic, and decision, with weights learned via Nelder-Mead optimization. We evaluate on 1,000 Visual Genome images using DETR, CLIP, and ViLT, and validate on 150 COCO images with no retraining. Across three fusion architectures, MCS discriminates quality with higher sensitivity than task accuracy alone (Spearman rho = 0.093 vs. 0.071). Perturbation experiments confirm each dimension responds independently to its failure mode with zero cross-talk. MCS is lightweight, requires no human annotation, and tells you not just that something broke, but what broke.
