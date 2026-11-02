---
title: "Latent Reasoning in Continuous Space for Unified Multimodal Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.42149"
tags: ["LARC", "连续空间推理", "统一多模态"]
---

# Latent Reasoning in Continuous Space for Unified Multimodal Models

提出在连续隐状态中推理的LARC框架，结合课程SFT与信息增益强化学习，GenEval上比BAGEL提升7个百分点。

[阅读原文](https://arxiv.org/abs/2610.42149)

## 内容

arXiv:2610.42149v1 Announce Type: cross
Abstract: Unified Multimodal Models (UMMs) achieve remarkable success on diverse multimodal understanding and generation tasks, yet they still struggle to effectively leverage language-based chain-of-thought reasoning for image generation. As a result, existing reasoning-augmented UMMs often fail to inherit the test-time scaling and fine-grained controllability observed in large language models. We attribute this failure to a fundamental modality mismatch: reasoning is performed in a discrete token space, whereas image generation operates in a continuous space. To bridge this gap, we introduce a Latent Reasoning framework in Continuous space (LARC), which alleviates the token-level bottleneck by reasoning over continuous hidden states. Specifically, the training framework consists of two stages: (i) curriculum supervised fine-tuning (SFT), and (ii) information-gain reinforcement learning (RL). First, the curriculum SFT stage gradually converts token-level reasoning into latent reasoning. Subsequently, the information-gain RL stage self-evolves latent reasoning without ground truth supervision. Experiments across diverse text-to-image generation benchmarks show that LARC consistently improves generation quality, prompt following, and compositional fidelity. Notably, LARC achieves state-of-the-art performance on GenEval with a 7%p gain over BAGEL and demonstrates clear test-time scaling behavior, outperforming token-based generation under both parallel and sequential test-time scaling strategies.
