---
title: "SHERPA: Style-Aware Adaptation for Open-Domain Panorama Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.12213"
tags: ["SHERPA", "全景生成", "风格适配"]
---

# SHERPA: Style-Aware Adaptation for Open-Domain Panorama Generation

提出SHERPA双适配器方法，在保持FLUX风格多样性的同时恢复等距柱状全景几何，参数仅增加0.08%。

[阅读原文](https://arxiv.org/abs/2606.12213)

## 内容

arXiv:2606.12213v2 Announce Type: replace
Abstract: In open-domain panorama generation, generating equirectangular projections (ERPs) of diverse scenes in diverse styles needs both correct spherical geometry and the requested style, and current models typically offer only one of the two. Fine-tuning a large text-to-image model such as FLUX on limited ERP datasets gains the geometry but tends to lose the style diversity of the base model. We define the style response as the difference between the predictions of the base model with and without a style phrase, and observe that adding it to the fine-tuned model restores the lost styles without training, while it triples the cost of generation and can break the spherical geometry. We propose Style-preserving spHERical Panorama Adaptation (SHERPA), which builds on this observation with two adapters. With a geometry adapter with no prompt input learning the spherical geometry from real ERPs and a style adapter learning the style response of the base model, SHERPA recovers 98% of the style of FLUX and keeps the ERP validity of the fine-tuned model, with only 0.08% more parameters and 1% more computational cost, while remaining competitive with state-of-the-art ERP models on photographic scenes. Since existing ERP metrics conflate photorealistic appearance with spherical geometry, we introduce PanoJudge, which checks geometry and style separately and joins them into one score.
