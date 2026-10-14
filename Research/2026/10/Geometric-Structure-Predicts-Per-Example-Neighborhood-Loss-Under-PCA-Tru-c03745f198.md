---
title: "Geometric Structure Predicts Per-Example Neighborhood Loss Under PCA Truncation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17742"
tags: ["PCA截断", "邻域稳定性", "表征几何"]
---

# Geometric Structure Predicts Per-Example Neighborhood Loss Under PCA Truncation

研究PCA截断下逐样本邻域损失，发现几何属性可预测嵌入压缩后的邻域保留差异。

[阅读原文](https://arxiv.org/abs/2610.17742)

## 内容

arXiv:2610.17742v1 Announce Type: new
Abstract: Dimensionality reduction can preserve the average performance of text embeddings even when a substantial fraction of their dimensions is removed. Aggregate metrics, however, do not reveal whether degradation is distributed uniformly across examples. We study per-example neighborhood stability under PCA truncation across static word embeddings and modern sentence encoders. Per-item neighbor retention varies widely and is predictable from geometric properties of the representation and its alignment with the retained PCA subspace. The fraction of centered-vector energy retained by the truncated subspace is strongest for CBOW and RI, with neighborhood contrast leading on SkipGram and the modern/Matryoshka settings (GTE approximately tied), while local density is associated with retention in marginal analysis but adds little unique information once energy and contrast are controlled (R-squared increments 0.001 to 0.010). Local intrinsic dimensionality accounts for more variation than density on modern sentence encoders in pairwise comparison. On SciFact, query density predicts retrieval degradation under aggressive compression; on NFCorpus the primary 32d association does not replicate, and a direct variance-restriction test leaves that null unresolved. Average compression performance conceals systematic per-example variation that geometry makes visible.
