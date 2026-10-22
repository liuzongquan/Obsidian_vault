---
title: "CoLVR: Enhancing Exploratory Latent Visual Reasoning via Contrastive Optimization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.08802"
tags: ["CoLVR", "潜在视觉推理", "对比学习"]
---

# CoLVR: Enhancing Exploratory Latent Visual Reasoning via Contrastive Optimization

用角度扰动引导的潜在对比目标与轨迹对比奖励优化MLLM潜在视觉推理，VSP提升5.83%、Jigsaw提升8.00%。

[阅读原文](https://arxiv.org/abs/2605.08802)

## 内容

arXiv:2605.08802v4 Announce Type: replace
Abstract: Due to the potential for exploratory reasoning of Latent Visual Reasoning, recent works tend to enable MLLMs (Multimodal Large Language Models) to perform visual reasoning by propagating continuous hidden states instead of decoding intermediate steps into discrete tokens. However, existing works typically rely on hard alignment objectives to force latent representations to match predefined visual features, thereby severely limiting the exploratory of latent reasoning process. To address this problem, we propose CoLVR (Contrastive Optimization for Latent Visual Reasoning). To obtain a more exploratory visual reasoning, CoLVR introduces a latent contrastive training framework. Firstly, CoLVR learns diverse and exploratory representations with a latent contrastive objective guided by angle-based perturbation, which expands the semantic latent space and avoids over-constrained embedding. Then, CoLVR employs a latent trajectory contrastive reward for RL (Reinforcement Learning) post-training to enable fine-grained optimization of latent visual reasoning process and thus fostering diverse reasoning behaviors. Experiments demonstrate that CoLVR significantly enhances the exploratory capability of latent representations, achieving average improvements of 5.83% on VSP and 8.00% on Jigsaw, while also outperforming existing latent models on out of domain benchmarks, with a 3.40% gain on MMStar. The data, codes, and models are released at https://github.com/Oscar-dzy/CoLVR.
