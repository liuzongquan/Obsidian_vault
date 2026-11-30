---
title: "Agree to Disagree: Multimodal Autonomous Negotiation and Calibration for Entity Representation Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36986"
tags: ["MANoR", "多模态实体", "知识图谱补全"]
---

# Agree to Disagree: Multimodal Autonomous Negotiation and Calibration for Entity Representation Learning

提出MANoR，让各模态作为自主语义代理协商后再融合，并做不确定性校准，KVC16K上Hits@1相对提升17.72%。

[阅读原文](https://arxiv.org/abs/2611.36986)

## 内容

arXiv:2611.36986v1 Announce Type: new
Abstract: Learning high-quality multimodal entity representations is essential for advancing reasoning tasks such as multimodal knowledge graph completion (MMKGC). However, rigid alignment in existing fusion strategies can bias representations toward a dominant anchor modality, weakening fine-grained complementary cues and propagating noisy signals into relational reasoning. To address these limitations, we propose MANoR, a Multimodal Autonomous Negotiation framework for calibrated Representation learning. MANoR treats modalities as autonomous semantic agents that negotiate before fusion. Specifically, MANoR preserves modality-specific semantics through centroid-guided subspace contraction, which reduces unstable centroid-relative dispersion while retaining entity-level residual semantics. On this stabilized basis, negotiated attention enables selective cross-modal interaction without collapsing modality boundaries. As modalities can still differ in reliability after interaction, uncertainty calibrated fusion estimates dimension-level aleatoric uncertainty and modality-level reliability to compute relation-aware fusion weights. In this way, MANoR couples modality autonomy, selective interaction, and calibrated integration within a unified representation learning framework. Experiments on MKG-W, MKG-Y, TIVA, and KVC16K show that MANoR consistently outperforms strong MMKGC baselines, achieving a relative Hits@1 gain of up to 17.72% on KVC16K. Our code can be found at https://github.com/HubuKG/MANoR.
