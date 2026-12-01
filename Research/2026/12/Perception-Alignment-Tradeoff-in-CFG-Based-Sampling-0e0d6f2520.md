---
title: "Perception-Alignment Tradeoff in CFG Based Sampling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39906"
tags: ["CFG", "信息论", "对齐-感知权衡"]
---

# Perception-Alignment Tradeoff in CFG Based Sampling

用信息论证明CFG下条件对齐与感知代价存在凸权衡，并表明标准CFG未达最优前沿。

[阅读原文](https://arxiv.org/abs/2611.39906)

## 内容

arXiv:2611.39906v1 Announce Type: cross
Abstract: Classifier-free guidance (CFG) is a standard and highly effective tool for conditioning diffusion models. Yet, its scale is largely chosen empirically: too little guidance weakens prompt adherence, while too much reduces diversity and introduces artifacts. Moderate guidance often improves image quality, but how much alignment does it gain, at what perceptual cost, and could other methods do better? We address these questions through an information-theoretic framework and prove a sharp, convex tradeoff: greater condition alignment incurs an unavoidable, increasingly steep perceptual cost. This tradeoff is intrinsic to the model, computable directly from its conditional and unconditional denoisers without additional critics. We extend this tradeoff to a third dimension, diversity, by measuring how much of the model's unconditional distribution remains covered under guidance. Experiments across diverse, widely adopted diffusion models show that standard CFG falls short of the optimal frontier and that alternative guidance methods can outperform it, turning guidance-scale selection from trial and error into a measurable tradeoff.
