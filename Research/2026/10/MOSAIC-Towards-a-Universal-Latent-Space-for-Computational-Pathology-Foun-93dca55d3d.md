---
title: "MOSAIC: Towards a Universal Latent Space for Computational Pathology Foundation Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33059"
tags: ["MOSAIC", "病理基础模型", "潜空间对齐"]
---

# MOSAIC: Towards a Universal Latent Space for Computational Pathology Foundation Models

MOSAIC系统比较12个patch级与6个slide级病理基础模型的潜空间相似性与对齐策略，评估跨模型一致性、检索、几何保持与下游多实例学习。

[阅读原文](https://arxiv.org/abs/2610.33059)

## 内容

arXiv:2610.33059v1 Announce Type: new
Abstract: Pathology foundation models (PFMs) differ substantially in architecture, pretraining objective, training data and representation dimensionality, yet it remains unclear whether they learn fundamentally different feature spaces or alternative coordinate systems of a shared underlying representation. We present MOSAIC, a systematic study of latent-space similarity, alignment and interoperability across $12$ patch-level and $6$ slide-level PFMs. We first quantify representational agreement using complementary similarity measures and analyze how architecture, pretraining objective, network depth and magnification influence latent geometry. We then evaluate multiple alignment strategies for mapping independently learned representations into a common latent space. The resulting representations are evaluated through cross-model agreement, retrieval, geometry preservation, and downstream multiple-instance learning across molecular and morphological prediction tasks. MOSAIC provides a unified framework for studying whether heterogeneous PFMs can move beyond representational similarity toward a shared and functionally transferable pathology representation space. Our code, benchmarks and additional results are available at https://researchsubmissions66.github.io/MOSAIC/.
