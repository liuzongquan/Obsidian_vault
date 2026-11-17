---
title: "PEETS: Preference-aware Embeddings with Explicit Tree Structure for Auxiliary Product Bundling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20726"
tags: ["PEETS", "树结构嵌入", "商品捆绑"]
---

# PEETS: Preference-aware Embeddings with Explicit Tree Structure for Auxiliary Product Bundling

提出PEETS，在训练时用层次与负样本对比正则化点击转化模型做辅营商品捆绑，线上人均GMV提升8.20%。

[阅读原文](https://arxiv.org/abs/2611.20726)

## 内容

arXiv:2611.20726v1 Announce Type: new
Abstract: Auxiliary products such as flight protection and flexible-change services are recommended alongside primary travel purchases. This setting creates a granularity ambiguity: SKUs within one product type share semantics but differ in price and coverage, while rejecting one offer does not imply disinterest in the entire type. We present \textbf{PEETS} (\textbf{P}reference-aware \textbf{E}mbeddings with \textbf{E}xplicit \textbf{T}ree \textbf{S}tructure), a training-time framework for auxiliary product bundling. PEETS regularizes an existing click--conversion predictor through two conditional comparisons. Hierarchical Contrastive Loss uses the pair's common ancestor as a reference; Negative Contrastive Loss conditions structural sampling and comparison shifts on logged rejection events. Both act on shared SKU representations during training. This separates catalog relatedness from individual preference supervision and leaves the predictive serving path intact. PEETS achieves 78.20\% AUC, exceeding TWIN V2 by 0.90 percentage points and the matched base model by 1.15 points. In a 14-day online evaluation, gross auxiliary GMV per exposed user-day improves by 8.20\% over Policies, 3.06\% over Base, and 0.84\% over TWIN V2, with all three user-bootstrap 95\% intervals above zero. Bundling rate is 0.51 points below Policies. The cancellation interval's upper limit exceeds the prespecified margin. PEETS adds no auxiliary-loss computation to serving and records 42.1~ms p95 latency, compared with 42.0~ms for Base.
