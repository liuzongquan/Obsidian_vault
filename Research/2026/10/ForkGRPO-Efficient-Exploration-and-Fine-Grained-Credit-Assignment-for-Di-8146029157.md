---
title: "ForkGRPO: Efficient Exploration and Fine-Grained Credit Assignment for Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19408"
tags: ["ForkGRPO", "扩散语言模型", "信用分配"]
---

# ForkGRPO: Efficient Exploration and Fine-Grained Credit Assignment for Diffusion Language Models

提出ForkGRPO强化学习框架，从高熵中间状态采样多续写并做段级信用分配，在四个基准中三个取得最佳表现，比JustGRPO最高提升1.2个百分点并减少最多27.8%生成token。

[阅读原文](https://arxiv.org/abs/2610.19408)

## 内容

arXiv:2610.19408v1 Announce Type: new
Abstract: Diffusion large language models (dLLMs) have advanced rapidly, yet strengthening their reasoning through reinforcement learning (RL) remains an open challenge. Any-order generation can suffer from entropy degradation, which narrows the reasoning paths available for exploration. Recent work mitigates this issue by applying standard GRPO with left-to-right generation. However, independently generating every rollout from the input prompt can leave alternative continuations from intermediate states underexplored, while trajectory-level advantages assign uniform credit to all tokens without distinguishing the contributions of individual reasoning segments. We propose ForkGRPO, an RL framework that couples efficient exploration with fine-grained segment-level credit assignment. It samples multiple continuations from high-entropy intermediate states along a reference trajectory, prioritizing textual boundaries and reusing shared prefixes. The continuations provide complementary learning signals: within-state group-relative advantages guide which continuations to reinforce, while Monte Carlo state-value differences indicate which reasoning segments improve expected outcomes. Among the evaluated architecture-preserving RL methods, ForkGRPO achieves the best performance on three of four benchmarks, while improving over the directly comparable JustGRPO by up to 1.2 percentage points and using up to 27.8% fewer generated tokens. ForkGRPO-Fast further achieves a $2.49\times$ training wall-clock speedup with negligible accuracy loss.
