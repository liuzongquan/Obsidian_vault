---
title: "Training-Time Domain Transfer for Generator-Free Diagnostics on Novel Modalities in Computational Pathology"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02931"
tags: ["训练时域迁移", "病理诊断", "虚拟染色"]
---

# Training-Time Domain Transfer for Generator-Free Diagnostics on Novel Modalities in Computational Pathology

提出训练时域迁移，用合成目标域数据训练后直接诊断真实输入，与基准一致性高于推理时虚拟染色。

[阅读原文](https://arxiv.org/abs/2611.02931)

## 内容

arXiv:2611.02931v1 Announce Type: cross
Abstract: Novel imaging modalities promise improved diagnostics, but AI development is constrained by scarce training data. Inference-time domain transfer can address this by mapping novel modalities to established ones, enabling reuse of existing diagnostic models. However, this introduces hallucination risks, computational overhead, and regulatory complexity. Inspired by sim-to-real transfer, we propose training-time domain transfer, generating synthetic target-domain training data from archived routine samples to enable direct diagnosis on real inputs without inference-time generation. Using unstained prostate histopathology as a proof-of-concept, we compare this approach with inference-time virtual staining and conventional H&E-based cancer detection. Training-time transfer achieved higher concordance with the conventional benchmark than virtual staining for both raw (Cohen's $\kappa$=0.59 vs. 0.37; Gwet's AC1=0.73 vs. 0.29) and deparaffinized tissue ($\kappa$=0.66 vs. 0.61; AC1=0.73 vs. 0.64), supporting its potential for emerging diagnostic modalities.
