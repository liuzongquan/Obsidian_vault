---
title: "CGM: Chaos-Guided Graph Attention and Expert Routing for Autism Stereotypy Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25730"
tags: ["CGM", "孤独症刻板行为", "混沌引导图注意力"]
---

# CGM: Chaos-Guided Graph Attention and Expert Routing for Autism Stereotypy Detection

提出混沌引导图注意力与专家路由模型，用角速度样本熵驱动计算，平衡准确率0.930。

[阅读原文](https://arxiv.org/abs/2611.25730)

## 内容

arXiv:2611.25730v1 Announce Type: new
Abstract: Skeleton graph attention for autism video analysis weights joints by content alone, giving an erratic wrist the same standing as a still one. Stereotypy, however, is defined by how unpredictably movement unfolds rather than how much of it occurs: in our cohort, every amplitude-based kinematic descriptor falls in stereotyped clips, while windowed Sample Entropy of angular velocity alone rises (Hedges' g = +1.05). We compute this irregularity as a per-joint, per-frame tensor that structurally drives computation. The proposed chaos-guided graph attention and mixture-of-experts model (CGM) couples two mechanisms. First, a learned pairwise term added to the graph-attention logit concentrates attention on irregular joints and re-ranks the remaining edge weight toward jointly irregular pairs; its unconstrained coefficient neither vanishes nor inverts, and zeroing the tensor realigns attention in 94% of clips. Second, a gate conditioned on the same signal routes each frame to two of four experts, whose weights track frame-level irregularity. Under subject-grouped five-fold cross-validation on 116 clips, CGM reaches 0.930 balanced accuracy, exceeding the graph-attention baseline by +0.187; the component ordering replicates on the public MMASD dataset, and on held-out Panoptic Studio sessions, CGM keeps 0.86 specificity without retraining, against at most 0.35 for chaos-free baselines. In ablation, routing without irregularity yields no reliable gain, whereas chaos modulation alone contributes +0.132. A severity index from the same tensor reaches 0.87 split-half reliability, separates the cohorts with Hedges' g = +1.08, and stays consistent within children across therapy recordings, supporting video-only monitoring of stereotypy during intervention.
