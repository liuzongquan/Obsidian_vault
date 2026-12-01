---
title: "A Unified Attention U-Net Framework for Cross-Modality Tumor Segmentation in MRI and CT"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.06187"
tags: ["Attention U-Net", "跨模态分割", "肿瘤"]
---

# A Unified Attention U-Net Framework for Cross-Modality Tumor Segmentation in MRI and CT

单一Attention U-Net联合训练脑MRI与肺CT肿瘤分割，MRI Dice 0.83而CT仅0.55。

[阅读原文](https://arxiv.org/abs/2601.06187)

## 内容

arXiv:2601.06187v2 Announce Type: replace
Abstract: We study whether a single segmentation network can serve two imaging domains that differ in modality, anatomy, and lesion size. We train one Attention U-Net jointly on brain MRI (BraTS 2021) and lung CT (LIDC-IDRI), using a common input format, attention-gated skip connections, and a Focal Tversky loss, without modality-specific encoders or domain adaptation. On held-out test data, the model reaches a Dice score of 0.83 on MRI but only 0.55 on CT, while the aggregated score across both datasets is 0.64. The gap shows that a single aggregate metric can hide large differences between domains, and that unified models should be evaluated and reported per domain. We release our code as a simple, reproducible starting point for cross-modality tumor segmentation.
