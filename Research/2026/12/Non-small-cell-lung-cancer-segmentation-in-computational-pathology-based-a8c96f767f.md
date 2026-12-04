---
title: "Non-small cell lung cancer segmentation in computational pathology based on rule-based synthetic training data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05295"
tags: ["合成病理数据", "NSCLC分割", "规则生成"]
---

# Non-small cell lung cancer segmentation in computational pathology based on rule-based synthetic training data

用规则化参数合成15000张NSCLC病理图训练分割模型，直接迁移真实数据Dice达0.68与0.73。

[阅读原文](https://arxiv.org/abs/2612.05295)

## 内容

arXiv:2612.05295v1 Announce Type: cross
Abstract: Deep learning in digital pathology is constrained by the acquisition, annotation and sharing of patient images. Here, we show that rule-based, parameterized synthetic data generation, which is fundamentally different from generative models, can represent normal lung architecture and complex tumor morphology without learned image generation. We implement it as the MIRA non-small cell lung cancer (NSCLC) simulation, in which expert-defined rules incorporate pathology knowledge to yield photo-realistic histopathology images with automatic pixel-level labels. A multiclass segmentation model trained exclusively on 15,000 synthetic NSCLC images transferred without fine-tuning to two real lung histopathology datasets (global Dice, 0.68 and 0.73; real-data baselines, 0.77 and 0.83). Its frozen encoder supported lung cancer subtyping through multiple-instance learning (AUROC, 0.93). Applied without adaptation to 30 post-neoadjuvant NSCLC specimens, the model enabled automated residual viable tumor quantification that correlated with median assessments from 30 thoracic pathologists (Pearson $r$, 0.85). These findings support parameterized synthetic data generation as a scalable source of supervised training data for real lung cancer histopathology without learned generative image models or target-domain fine-tuning.
