---
title: "Flow Equivariant World Models: Structured Memory for Dynamic Environments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.01075"
tags: ["流等变世界模型", "结构化记忆", "部分可观测"]
---

# Flow Equivariant World Models: Structured Memory for Dynamic Environments

提出遵守时间参数化对称性的流等变世界模型，用等变潜记忆在部分可观测视频预测上超越扩散与循环基线。

[阅读原文](https://arxiv.org/abs/2601.01075)

## 内容

arXiv:2601.01075v3 Announce Type: replace-cross
Abstract: Embodied systems experience the world as 'a symphony of flows': a combination of many continuous streams of sensory input coupled to self-motion, interwoven with the dynamics of external objects. These sensory streams and the underlying dynamics of the world obey smooth, time-parameterized symmetries which existing world models ignore. Without a memory that respects this structure, partial observability presents a major obstacle to existing methods: each observation reveals only a fraction of the world, while unobserved regions continue to evolve. In this work, we introduce Flow Equivariant World Modeling, a framework that leverages time-parameterized symmetries within a latent memory for stable and accurate dynamics prediction over long horizons. The latent memory shifts and transforms equivariantly with self-motion and inferred external object motion, keeping information about out-of-view regions aligned as time progresses. We demonstrate the advantage of this framework over state-of-the-art diffusion, memory-augmented, and recurrent world model architectures on 2D and 3D partially observed video world modeling benchmarks. More broadly, our results suggest that predictive representations become more powerful when they are organized in line with the temporal and dynamical structure of the world they model. Project page: https://flowequivariantworldmodels.github.io/
