---
title: "LoopRPT: Reinforcement Pre-Training for Looped Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.19714"
tags: ["LoopRPT", "循环语言模型", "强化预训练"]
---

# LoopRPT: Reinforcement Pre-Training for Looped Language Models

提出LoopRPT，将下一token预测重构为下一token推理，用EMA教师与噪声潜在回放对隐状态施加强化信号，在Ouro上改善精度-计算权衡。

[阅读原文](https://arxiv.org/abs/2603.19714)

## 内容

arXiv:2603.19714v2 Announce Type: replace
Abstract: Looped language models (LoopLMs) perform iterative latent computation to refine internal representations, offering an alternative to explicit chain-of-thought (CoT) reasoning. However, existing reinforcement learning (RL) paradigms primarily target output tokens, creating a structural mismatch with looped architectures whose reasoning unfolds implicitly. In this work, we propose LoopRPT, a reinforcement pre-training framework tailored for LoopLMs. By reframing next-token prediction as a next-token reasoning task, LoopRPT assigns reinforcement signals directly to latent steps using an EMA teacher reference and noisy latent rollouts. This formulation enables RL to directly shape intermediate representations, compressing effective reasoning into fewer iterations. We instantiate LoopRPT on Ouro across multiple model scales. Results show that LoopRPT improves per-step representation quality and achieves Pareto dominance in accuracy-computation trade-offs. Large gains on hard tokens indicate that LoopRPT enhances early-stage reasoning rather than merely encouraging premature exits. Our findings highlight reinforcement pre-training as a principled paradigm for learning efficient latent reasoning in LoopLMs.
