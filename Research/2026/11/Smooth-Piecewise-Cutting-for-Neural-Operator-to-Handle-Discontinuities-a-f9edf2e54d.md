---
title: "Smooth Piecewise Cutting for Neural Operator to Handle Discontinuities and Sharp Transitions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.19823"
tags: ["Cut-DeepONet", "神经算子", "间断捕捉"]
---

# Smooth Piecewise Cutting for Neural Operator to Handle Discontinuities and Sharp Transitions

提出两阶段Cut-DeepONet，将区域切分与间断定位分离，在低分辨率数据下优于SOTA且参数更少。

[阅读原文](https://arxiv.org/abs/2605.19823)

## 内容

arXiv:2605.19823v3 Announce Type: replace-cross
Abstract: Neural operators have achieved strong performance in learning solution operators of partial differential equations (PDEs), but their inherently continuous representations struggle to capture discontinuities and sharp transitions. Existing approaches typically approximate such features within continuous function spaces, often requiring increased model capacity and high-resolution data. In this work, we propose Cut-DeepONet, a two-stage training framework that explicitly models discontinuities while reducing learning complexity. Our approach reformulates the problem via a lifting strategy, partitioning the domain into smooth subregions while representing discontinuities as boundaries in a higher-dimensional space. This separation aligns the operator learning task with the inductive bias of neural networks and avoids directly approximating discontinuities. An additional network predicts input-dependent discontinuity locations for unseen inputs, which are then used to guide the neural operator in generating smooth components within each region. Experiments on benchmark PDEs show that Cut-DeepONet outperforms state-of-the-art methods, even when trained on low-resolution datasets. The method excels on problems with discontinuities and sharp transitions, while using fewer trainable parameters. Our results highlight the benefits of changing the representation of operator learning rather than increasing model complexity.
