---
title: "SCULPT: Selective Consensus Unlearning via Layer-Scaled Pooled Task-Vectors for Trustworthy Vision Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04689"
tags: ["SCULPT", "概念遗忘", "ViT"]
---

# SCULPT: Selective Consensus Unlearning via Layer-Scaled Pooled Task-Vectors for Trustworthy Vision Transformers

提出SCULPT后训练框架，用信号-偏差门控与层级缩放合并task vector实现视觉概念遗忘，兼顾ImageNet保持。

[阅读原文](https://arxiv.org/abs/2612.04689)

## 内容

arXiv:2612.04689v1 Announce Type: new
Abstract: Vision foundation models trained on web-scale corpora can internalize sensitive, proprietary, or potentially hazardous visual concepts. After deployment, suppressing such concepts through full retraining is often computationally prohibitive. Prior work negates fine-tuned task vectors in parameter space, a gradient-free editing step given fine-tuned checkpoints. Existing sign-consensus methods estimate task vectors from multiple models fine-tuned under different hyperparameters, keep only components with consistent signs across models, and unlearn by subtracting the aggregated vector from the original model. Although effective, this rule is overly restrictive: if any model disagrees in sign on a coordinate, that coordinate is discarded. To address this, we introduce SCULPT (Selective Consensus Unlearning via Layer-scaled Pooled Task-vectors), a post-hoc framework for domain-level visual concept unlearning that reuses checkpoint pools from fine-tuning sweeps. SCULPT first applies a per-coordinate signal-to-deviation gate that filters updates relative to trajectory dispersion and prunes low-signal updates from the active voter pool. It then enforces sign consensus among the remaining checkpoints and rescales layer groups of the merged task vector by inverse-norm factors, balancing updates across depth. Across three backbone sizes and eight datasets, SCULPT yields improved forgetting accuracy relative to several baseline unlearning methods while maintaining competitive ImageNet retention. Locked-parameter ablations show that removing directional filtering degrades performance on certain tasks, while removing layer-wise scaling produces different task-dependent failures. These findings support a modular framework in which consensus filtering and layer scaling are selected per task. Code: https://github.com/mgradyn/SCULPT.
