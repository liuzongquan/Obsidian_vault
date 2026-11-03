---
title: "DELTA: Robustly Training Label-Conditional Diffusion Models with Weak Annotations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.03016"
tags: ["DELTA", "标签条件扩散", "弱标注"]
---

# DELTA: Robustly Training Label-Conditional Diffusion Models with Weak Annotations

提出DELTA把真实标签视为隐变量，用变分目标统一处理噪声、模糊与缺失标签下的扩散模型训练。

[阅读原文](https://arxiv.org/abs/2510.03016)

## 内容

arXiv:2510.03016v3 Announce Type: replace-cross
Abstract: While label-conditional diffusion models have recently exhibited remarkable generative capabilities, their success heavily relies on massive, cleanly labeled datasets. In practice, categorical supervision is rarely perfect: it is often corrupted by noise, clouded by ambiguity, or partially missing. Training directly on such weak annotations severely degrades generation quality, and existing robust methods offer only fragmented solutions that depend on scarce auxiliary priors. To overcome these limitations, we propose DELTA, a unified framework that robustly trains Diffusion modELs across all three weak annoTAtion types. By treating the unknown true label as a latent variable, DELTA optimizes a principled variational objective that jointly recovers the clean data distribution and infers the true label posteriors. To make this joint training computationally tractable, we further introduce a median-centered timestep sampling strategy that efficiently concentrates estimation where the diffusion process is most informative. Extensive experiments on synthetic and real-world benchmarks demonstrate that DELTA produces high-fidelity, class-consistent samples across diverse weak supervision scenarios, outperforming specialized baselines while demanding strictly less prior knowledge.
