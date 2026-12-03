---
title: "Systematic Evaluation of Underwater Image Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.11425"
tags: ["水下重建", "PGC-AUC", "VLM评估"]
---

# Systematic Evaluation of Underwater Image Reconstruction

提出系统评估框架结合统计分析与新指标PGC-AUC，评估水下图像重建模型与VLM，发现最佳VLM与SOTA UIR方法性能相当。

[阅读原文](https://arxiv.org/abs/2608.11425)

## 内容

arXiv:2608.11425v2 Announce Type: replace
Abstract: Underwater image reconstruction aims to recover how a scene would appear without water. Existing evaluations offer limited insight into how accurately methods recover scene appearance, how consistently they restore the same scene as the camera moves, and how their performance varies with water conditions. We introduce a framework that systematically evaluates all three. We combine statistical analysis and standard image quality metrics with a new whole-image metric, Perceptually Gated Color AUC (PGC-AUC), which gives credit for accurate color where local appearance matches the reference. We evaluate methods ranging from underwater image reconstruction (UIR) models that use explicit but approximate models of scattering to vision-language models (VLMs) trained without an explicit underwater image formation model. To assess the robustness of our synthetic benchmark, we test how method rankings change with source imagery, depth data, and simulator settings. Overall, the best VLM performs on par with the state-of-the-art UIR method in our study. Qualitative comparisons on real underwater scenes support our findings.
