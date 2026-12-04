---
title: "RAPID: How to distill models in-domain (fast)"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06138"
tags: ["RAPID", "域内蒸馏", "视觉基础模型"]
---

# RAPID: How to distill models in-domain (fast)

提出小数据快速域内蒸馏配方RAPID，结合渐进分辨率、token丢弃与多层特征蒸馏，ImageNet蒸馏算力减5倍，ViT-S在7k-197k样本下接近DINOv2-B教师。

[阅读原文](https://arxiv.org/abs/2612.06138)

## 内容

arXiv:2612.06138v1 Announce Type: new
Abstract: Vision foundation models provide strong general-purpose features, but their size and compute requirements make them impractical for many real-world deployments. At the same time, typical application domains often require only a fraction of the foundation model's capabilities. This mismatch makes in-domain distillation attractive: rather than preserving generality, a foundation model is compressed into a compact specialist for the target domain. Existing distillation methods, however, are compute-intensive and utilize large generic datasets, making distillation prohibitive for data- and compute-constrained practitioners. We present a simple recipe for fast distillation on small data that combines progressive resolution scaling, token dropping, and multi-layer feature distillation. Our approach outperforms state-of-the-art models on ImageNet distillation with 5x less compute. We show in-domain distillation of a ViT-S from scratch on 7k to 197k samples to work surprisingly well. It outperforms DINOv2-S and almost matches its DINOv2-B teacher performance on eight in-domain evaluations. Our recipe RAPID retains high performance at low compute budgets, generalizes across diverse foundation models (CLIP, C-RADIOv3, DINOv3), and benefits from larger teachers in narrow domains. Code and models will be released at https://github.com/ecker-lab/rapid/.
