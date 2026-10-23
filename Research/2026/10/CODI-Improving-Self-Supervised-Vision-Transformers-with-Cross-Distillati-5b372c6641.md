---
title: "CODI: Improving Self-Supervised Vision Transformers with Cross Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30639"
tags: ["CODI", "自蒸馏", "ViT"]
---

# CODI: Improving Self-Supervised Vision Transformers with Cross Distillation

将教师类别token分布混入patch目标，改善自监督ViT的稠密预测。

[阅读原文](https://arxiv.org/abs/2610.30639)

## 内容

arXiv:2610.30639v1 Announce Type: new
Abstract: Self-supervised Vision Transformers learn strong image-level representations, but their patch-level representations can be unreliable for dense prediction. We study this mismatch and find that the class token concentrates global semantics on a small number of representative patches, while dense prediction errors often occur on low-attention regions. We provide a local gradient analysis showing that, along the [CLS] attention readout, image-level self-distillation gradients are weighted by [CLS]-to-patch attention mass. To provide masked patches with global semantics without changing the architecture, we propose Cross Distillation (CODI), which mixes a small amount of the teacher class-token distribution into each teacher patch-token target. CODI gives every masked patch an attention-independent semantic correction while preserving the standard self-distillation architecture. Experiments on dense and image-level benchmarks show that CODI improves both dense and image-level performance under aligned pretraining settings. Code is available at https://github.com/EldercatSAM/CODI.
