---
title: "Growing to See: Efficient Pretraining of Self-Supervised Vision Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16817"
tags: ["渐进深度增长", "自监督ViT", "预训练"]
---

# Growing to See: Efficient Pretraining of Self-Supervised Vision Transformers

系统研究渐进深度增长在MAE和DINOv3中的效果，减少13.9-24.8%训练FLOPs并提升下游性能。

[阅读原文](https://arxiv.org/abs/2610.16817)

## 内容

arXiv:2610.16817v1 Announce Type: cross
Abstract: Progressive depth growth builds large networks by starting with shallow models and inserting layers during training. Recent advances in large language models have renewed interest in this longstanding approach, demonstrating benefits for training efficiency and reasoning alongside changes in internal computations. However, how growing affects representation quality and computational patterns in self-supervised vision transformers remains unclear. In this work, we systematically investigate progressive depth growth in two popular self-supervised families, namely masked autoencoders (MAE) and DINOv3, and analyze how growing affects downstream performance, intermediate representations, and internal computations. Across global and dense tasks, we show that growing improves downstream performance while reducing training FLOPs by 13.9--24.8%, with ImageNet linear-probe accuracy gains of up to 3.36 percentage points. Growing also improves downstream performance at intermediate layers and reshapes internal computational patterns, introducing recurring alternations between global and localized attention in MAE and earlier local-to-global attention progression in self-distilled DINOv3. Together, these findings establish progressive depth growth as an effective and efficient pretraining strategy for improving downstream performance across global and dense visual tasks with less computation, and advance our understanding of how growing shapes visual computation.
