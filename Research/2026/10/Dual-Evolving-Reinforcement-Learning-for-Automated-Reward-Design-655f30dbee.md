---
title: "Dual-Evolving Reinforcement Learning for Automated Reward Design"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2512.13399"
tags: ["DERL", "自动奖励设计", "策略梯度"]
---

# Dual-Evolving Reinforcement Learning for Automated Reward Design

提出双演化强化学习DERL，让外层奖励提议者从内层策略验证表现中学习策略梯度，在ALFWorld、ScienceWorld与数学推理上优于基线。

[阅读原文](https://arxiv.org/abs/2512.13399)

## 内容

arXiv:2512.13399v3 Announce Type: replace-cross
Abstract: Crafting effective reward signals remains a central challenge in reinforcement learning (RL) for complex reasoning. Existing methods for automated reward optimization search with a fixed proposer which never learns from its costly trials. We present Dual-Evolving Reinforcement Learning (DERL), a dual-training framework for autonomous discovery of reward structures. An outer-loop proposer composes a reward from task primitives, and an inner policy trains with this reward. The proposer itself learns by policy gradient from the validation performance of the inner policy. Thus, DERL utilizes past-trial feedback to shape its reward-proposal distribution, an empirical meta-gradient of task success. We validate DERL on embodied (ALFWorld), scientific (ScienceWorld), and mathematical (GSM8K, MATH) reasoning. On multi-turn agent benchmarks, DERL outperforms strong baselines, significantly on out-of-distribution tasks. In mathematics, DERL improves on the outcome reward where directly added primitives hurt. Further analyses under matched compute show that our proposer effectively captures the meta-gradient to discover useful reward signals.
