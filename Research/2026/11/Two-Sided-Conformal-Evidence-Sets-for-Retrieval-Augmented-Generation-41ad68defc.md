---
title: "Two-Sided Conformal Evidence Sets for Retrieval-Augmented Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10335"
tags: ["RAG", "共形预测", "证据集"]
---

# Two-Sided Conformal Evidence Sets for Retrieval-Augmented Generation

论文提出双侧共形证据集CES，对支持与反驳分别给出有限样本覆盖保证，实测覆盖偏差在3.0与5.4个百分点内。

[阅读原文](https://arxiv.org/abs/2611.10335)

## 内容

arXiv:2611.10335v1 Announce Type: cross
Abstract: Retrieval-augmented generation (RAG) can surface passages that support a claim, contradict it, or fail to address it, yet existing calibrated grounding methods are typically one-sided and model only supporting evidence. We introduce Conformal Evidence Sets (CES), a two-sided framework that returns separate support and refutation sets with finite-sample inclusion coverage of at least $1-\alpha$ on each side under exchangeability; a Bonferroni union yields joint coverage of at least $1-2\alpha$. On labeled candidate pools from the contrastive VitaminC benchmark, CES closely tracks nominal coverage across $\alpha\!\in\!\{0.05,0.10,0.15,0.20,0.30\}$, with maximum deviations of $3.0$ percentage points for support and $5.4$ for refutation, and reaches essentially the same empirical coverage--size frontier as a test-tuned fixed-threshold heuristic without any test exposure. Stress tests mark the boundary of that guarantee: under FEVER distribution shift both sides under-cover, by up to $12.7$ percentage points, and support-side group-stratified recalibration substantially reduces the support gap. Scorer swaps, hard-negative retrieval, cross-dataset transfer, and a live end-to-end pilot expose a clear separation: when exchangeability holds and relevant evidence is retrieved, evidence inclusion remains calibrated even with an imperfect scorer, whereas the support/refute verdict tracks scorer quality directly. Calibrated evidence coverage and reliable verdicts are therefore distinct properties and should be reported separately.
