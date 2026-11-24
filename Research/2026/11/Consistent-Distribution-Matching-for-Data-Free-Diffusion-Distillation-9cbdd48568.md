---
title: "Consistent Distribution Matching for Data-Free Diffusion Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.09221"
tags: ["分布匹配蒸馏", "无数据蒸馏", "1-NFE"]
---

# Consistent Distribution Matching for Data-Free Diffusion Distillation

提出无数据无模拟的分布匹配蒸馏，ImageNet 256单步FID 2.04、4步1.37。

[阅读原文](https://arxiv.org/abs/2610.09221)

## 内容

arXiv:2610.09221v2 Announce Type: replace-cross
Abstract: Flow and diffusion models suffer from slow inference due to computationally expensive numerical integration. Distillation provides a promising way for a student model to learn from a teacher's dynamics, enabling one-step or few-step generation. However, existing methods often depend on curated distillation datasets, orchestration of multiple objectives, costly teacher rollouts, or auxiliary proxy networks, which complicate model training and scaling. In this work, we propose Consistent Distribution Matching, a simulation-free and data-free distillation method for accelerating diffusion and flow models while preserving strong generative capacity of the teacher model. Our key insight is to unify sample generation and score estimation with one student network, which greatly simplifies the distribution matching distillation pipeline. Thus, our framework uses only two models, a frozen teacher and a trainable student, and optimizes one objective. We prove that minimizing our objective indicates Wasserstein convergence of the student flow-map pushforwards to the teacher marginals. On ImageNet 256$\times$256, our method attains an FID of 2.04 with a single function evaluation (1-NFE) and a 4-NFE FID of 1.37, surpassing the state-of-the-art distillation baselines without data. On text-to-image distillation tasks, our method also enable fast high-fidelity generation with no image data required. Our code code and model are available at https://consistentdmd.github.io/.
