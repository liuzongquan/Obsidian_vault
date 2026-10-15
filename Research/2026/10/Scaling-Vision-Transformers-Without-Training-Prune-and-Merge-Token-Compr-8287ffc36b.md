---
title: "Scaling Vision Transformers Without Training: Prune-and-Merge Token Compression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18039"
tags: ["ViT", "token压缩", "免训练"]
---

# Scaling Vision Transformers Without Training: Prune-and-Merge Token Compression

提出免训练Prune-and-Merge ViT框架，结合剪枝与合并并引入RAD与PFR鲁棒性指标。

[阅读原文](https://arxiv.org/abs/2610.18039)

## 内容

arXiv:2610.18039v2 Announce Type: cross
Abstract: Vision Transformers achieve strong performance but incur high computational costs from quadratic token interactions. Training-free token reduction methods improve efficiency, but their robustness remains underexplored. We propose Prune-and Merge ViT, a training-free framework for off-the-shelf models. It combines class attention-based pruning with similarity-based merging to reduce redundancy while preserving semantic information. To evaluate robustness we introduce two metrics. Relative Accuracy Drop (RAD) measures relative accuracy degradation under transformations, and Prediction Flip Rate (PFR) quantifies prediction consistency. On pretrained ViT and DeiT, Prune-and-Merge reduces computation competitively while maintaining robustness and better accuracy than existing token reduction methods. Our analysis suggests that hybrid token reduction does not introduce hallucination-like behavior and preserves prediction stability for common image transformations.
