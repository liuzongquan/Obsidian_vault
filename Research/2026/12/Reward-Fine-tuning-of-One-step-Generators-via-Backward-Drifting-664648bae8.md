---
title: "Reward Fine-tuning of One-step Generators via Backward Drifting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03760"
tags: ["后向漂移", "一步生成", "奖励微调"]
---

# Reward Fine-tuning of One-step Generators via Backward Drifting

提出Backward Drifting基于WGF后向离散化，稳定一步生成器的奖励微调。

[阅读原文](https://arxiv.org/abs/2612.03760)

## 内容

arXiv:2612.03760v1 Announce Type: cross
Abstract: Reward fine-tuning of one-step generators remains challenging, since existing alignment methods typically rely on tractable likelihoods or multi-step sampling trajectories, neither of which is available in one-step generators. To overcome this, recent works adopt drifting frameworks, which can be understood as a forward Euler discretization of a Wasserstein gradient flow (WGF) toward the target distribution. However, the forward Euler scheme is sensitive to the regularity of the energy, guaranteeing enegy decrease only for smooth energies with sufficiently small step sizes. In this work, we propose Backward Drifting, a stable post-training method for one-step generators based on the backward Euler discretization of the WGF, i.e., the JKO scheme. The backward scheme decreases the energy at every step for any step size and requires no smoothness of the energy. By formulating each JKO step as an unbalanced optimal transport problem, we derive a regression objective that requires neither adversarial training nor reward gradients. On 2D synthetic data, Backward Drifting converges stably across step sizes even when the forward method diverges. Across various image scales and rewards, Backward Drifting performs competitively with existing reward-gradient-free methods. In particular, it achieves state-of-the-art performance on SANA-Sprint with GenEval as the target reward.
