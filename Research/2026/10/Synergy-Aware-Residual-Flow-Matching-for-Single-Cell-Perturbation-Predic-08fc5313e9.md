---
title: "Synergy-Aware Residual Flow Matching for Single-Cell Perturbation Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25021"
tags: ["SynGeneFlow", "单细胞扰动", "流匹配"]
---

# Synergy-Aware Residual Flow Matching for Single-Cell Perturbation Prediction

SynGeneFlow以加性先验为源学习残差流，提升组合扰动预测。

[阅读原文](https://arxiv.org/abs/2610.25021)

## 内容

arXiv:2610.25021v1 Announce Type: cross
Abstract: Predicting single-cell responses to genetic and chemical perturbations is important for understanding regulatory mechanisms and prioritizing therapeutic interventions. Existing methods have made progress by modeling perturbation-conditioned expression shifts with neural networks, graph priors, foundation-model representations, or distributional generative models. However, combinatorial perturbation prediction remains challenging because much of the response can be explained by additive single-perturbation effects, while the biologically informative signal often lies in a smaller non-additive residual induced by perturbation interactions. Directly generating the full post-perturbation expression profile may therefore allocate substantial capacity to the dominant additive component and underemphasize synergy-specific structure. To address this issue, we propose \textbf{SynGeneFlow}, a synergy-aware flow matching framework that anchors the source distribution at an additive prior and learns a residual flow toward the true perturbed state. SynGeneFlow further incorporates perturbation-conditioned gene interaction modeling, where a static gene-gene mask provides biological structure and a perturbation-dependent deformation bias dynamically modulates gene-gene coupling. To preserve population-level response structure, we align both endpoint distributions and biological residual distributions with MMD-based regularization. We evaluate SynGeneFlow on genetic and drug perturbation benchmarks under observed-single, held-out, and cross-modality settings. The results demonstrate that residualizing flow matching around additive perturbation effects provides a biologically grounded and robust framework for single-cell perturbation response prediction.
