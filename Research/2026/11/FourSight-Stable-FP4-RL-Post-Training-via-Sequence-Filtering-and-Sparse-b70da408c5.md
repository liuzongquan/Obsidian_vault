---
title: "FourSight: Stable FP4 RL Post-Training via Sequence Filtering and Sparse Channel Compensation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04887"
tags: ["FourSight", "NVFP4", "RL后训练"]
---

# FourSight: Stable FP4 RL Post-Training via Sequence Filtering and Sparse Channel Compensation

提出FourSight算法系统协同设计，用序列过滤与稀疏通道补偿稳定NVFP4强化学习后训练，步到精度提升1.76至2.60倍。

[阅读原文](https://arxiv.org/abs/2611.04887)

## 内容

arXiv:2611.04887v1 Announce Type: new
Abstract: Reinforcement learning (RL) post-training increasingly targets low-bit deployment, with NVFP4 weight-and activation quantization (W4A4) becoming the state-of-the-practice format. However, integrating NVFP4 into RL degrades rollout quality and amplifies cross-engine training-inference mismatch (TIM), destabilizing training. We show that these failures are concentrated rather than uniform - severely mismatched tail tokens concentrate in a few outlier sequences, while policy weights remain largely intact and quantization error concentrates in a few high-variance activation channels. Guided by this, we present FourSight, an algorithm-system co-design with two targeted solutions: TIM-aware sequence filtering that excludes drifted trajectories from policy updates, and sparse precision compensation that keeps only top-variance channels in BF16 while retaining native NVFP4 elsewhere. We further design a fused SpliceGEMM kernel with specialized prefill and decode datapaths to minimize overhead. FourSight sustains near-BF16 accuracy and strong FP4 deployment quality across models and engines, while improving step-to-accuracy by 1.76-2.60x and staying within 2.3% of FP4 step time up to 120B-scale models.
