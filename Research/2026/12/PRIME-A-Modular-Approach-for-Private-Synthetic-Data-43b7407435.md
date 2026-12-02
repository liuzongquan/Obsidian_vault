---
title: "PRIME: A Modular Approach for Private Synthetic Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02183"
tags: ["PRIME", "差分隐私", "合成数据"]
---

# PRIME: A Modular Approach for Private Synthetic Data

提出PRIME框架，将隐私测量集下的表格数据合成转为凸重加权问题，支持PrivatePGM失效的稠密测量集。

[阅读原文](https://arxiv.org/abs/2612.02183)

## 内容

arXiv:2612.02183v1 Announce Type: cross
Abstract: Generating differentially private (DP) synthetic tabular data remains a challenge, particularly when leveraging state-of-the-art query-answering mechanisms like ResidualPlanner or AIM+GReM. These mechanisms offer high utility through dense measurement collections $\mathcal{M}$; however, they are incompatible with existing synthesis tools. Specifically, graphical-model-based synthesis via PrivatePGM becomes intractable as the collection of private measurements becomes dense.
We introduce PRIME (Private Re-weighting of Initial Model Estimates), a scalable framework that decouples the synthesis process from the complexity of the measurement set by restricting the support to a subset of the overall domain. PRIME transforms the synthesis problem into a convex re-weighting task over a support set of size $K$. This formulation achieves an $\mathcal{O}(K \cdot |\mathcal{M}|)$ per-iteration complexity, providing a drop-in solution for synthesis from any collection of privatized measurements. We show that, when provided the same measurements, PRIME achieves error comparable to PrivatePGM while handling dense measurement sets where PrivatePGM fails. We prove that PRIME's expected loss approaches PrivatePGM's optimum at rate $\mathcal{O}(e^{D\_2}/K)$, where $D\_2$ measures the mismatch between the support generator and the target distribution. This theoretical relationship is demonstrated in an ablation study. Further empirical evaluation demonstrates that PRIME enables high-fidelity synthesis from query-answering mechanisms that were previously unusable for data generation.
