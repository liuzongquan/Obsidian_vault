---
title: "Are Joint-Embedding Predictive Objectives Effective for Longitudinal EHRs?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29528"
tags: ["JEPA", "电子病历", "MIMIC-IV"]
---

# Are Joint-Embedding Predictive Objectives Effective for Longitudinal EHRs?

在MIMIC-IV上验证JEPA用于纵向电子病历表征，三种表述均稳定训练但一致落后于掩码语言建模目标。

[阅读原文](https://arxiv.org/abs/2610.29528)

## 内容

arXiv:2610.29528v1 Announce Type: cross
Abstract: Masked language modelling (MLM) is the dominant pretraining objective for transformer encoders applied to longitudinal electronic health records (EHRs). However, reconstructing individual events may overemphasise noisy or weakly informative observations and does not explicitly encourage learning higher-level patient states. Joint-Embedding Predictive Architectures (JEPAs) instead learn by predicting representations in latent space and have shown strong performance in a variety of domains. In this paper, we investigate to what extent JEPA can be adapted to EHR sequence representation. Our empirical investigation using MIMIC-IV shows that although all three of our JEPA formulations train stably without representational collapse, they consistently underperform standard MLM. We find that target size, not target heterogeneity, increases prediction error, yet reducing the target size does not recover downstream performance. This suggests that stable latent prediction alone is insufficient for competitive EHR representation learning and highlights the challenge of defining clinically meaningful latent targets for EHR.
