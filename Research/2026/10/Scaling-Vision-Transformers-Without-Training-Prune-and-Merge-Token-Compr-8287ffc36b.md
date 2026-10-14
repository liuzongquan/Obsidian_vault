---
title: "Scaling Vision Transformers Without Training: Prune-and-Merge Token Compression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18039"
tags: ["Prune-and-Merge", "ViT", "免训练token压缩"]
---

# Scaling Vision Transformers Without Training: Prune-and-Merge Token Compression

提出免训练的Prune-and-Merge ViT框架，结合类别注意力剪枝与相似度合并压缩token，并给出RAD、PFR两项鲁棒性指标。

[阅读原文](https://arxiv.org/abs/2610.18039)

## 内容

arXiv:2610.18039v1 Announce Type: cross
Abstract: Vision Transformers achieve strong performance but incur high computational costs from quadratic token interactions. Training-free token reduction methods improve efficiency, but their robustness remains underexplored. We propose Prune-and Merge ViT, a training-free framework for off-the-shelf models. It combines class attention-based pruning with similarity-based merging to reduce redundancy while preserving semantic information. To evaluate robustness we introduce two metrics. Relative Accuracy Drop (RAD) measures relative accuracy degradation under transformations, and Prediction Flip Rate (PFR) quantifies prediction consistency. On pretrained ViT and DeiT, Prune-and-Merge reduces computation competitively while maintaining robustness and better accuracy than existing token reduction methods. Our analysis suggests that hybrid token reduction does not introduce hallucination-like behavior and preserves prediction stability for common image transformations.
