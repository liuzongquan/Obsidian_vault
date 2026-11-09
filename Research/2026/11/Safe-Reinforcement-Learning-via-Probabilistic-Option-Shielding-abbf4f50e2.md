---
title: "Safe Reinforcement Learning via Probabilistic Option Shielding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09197"
tags: ["概率选项屏蔽", "安全RL", "长时程安全"]
---

# Safe Reinforcement Learning via Probabilistic Option Shielding

论文提出概率选项屏蔽 POS，把概率逻辑屏蔽扩展到选项层面，在 LogiCity 导航任务上实现更安全的训练。

[阅读原文](https://arxiv.org/abs/2611.09197)

## 内容

arXiv:2611.09197v1 Announce Type: new
Abstract: Shielding is a safe reinforcement learning technique that provides safety guarantees while learning, by blocking unsafe actions. Traditional shielding relies on a complete model of the environment to provide long-term guarantees. Probabilistic logic shielding (PLS) lifts the requirement of having such model, but only considers safety in the short term, typically looking only one or few steps ahead. We propose Probabilistic Option Shielding (POS), which extends PLS to the option level, recovering long-horizon safety without reintroducing the need for a complete environment model. POS learns a model-free critic directly from one-step PLS signals, to estimate the probability that an entire option will complete safely under uncertainty. We evaluate POS on safe navigation tasks in the LogiCity environment, and show that it achieves considerably safer training while matching the task performance of standard step-level PLS and other safety related reinforcement learning baselines.
