---
title: "From Trajectories to Prefixes: Reusing Teacher Trajectories via Replayed Prefixes and Online Continuation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.19395"
tags: ["Prefix-GRPO", "教师轨迹", "智能体"]
---

# From Trajectories to Prefixes: Reusing Teacher Trajectories via Replayed Prefixes and Online Continuation

提出Prefix-GRPO将教师轨迹拆为可回放前缀与在线续写，统一前缀学习与GRPO，在TextCraft等任务提升小模型智能体。

[阅读原文](https://arxiv.org/abs/2607.19395)

## 内容

arXiv:2607.19395v2 Announce Type: replace-cross
Abstract: Small language models are attractive backbones for interactive agents, but direct distillation from strong teacher trajectories often turns rich multi-turn behavior into one-shot imitation targets. This is inefficient in long-horizon environments, where early decisions shape later states and rewards. We propose Prefix-GRPO, a reinforcement learning framework that decomposes teacher trajectories into replay-aligned prefix queries and online continuations. Each prefix is replayed in the environment to recover a valid intermediate state, after which the student continues online interaction and receives task reward. Unlike response-only GRPO, Prefix-GRPO also applies clipped policy updates to historical assistant tokens inside the replayed prefix, using a policy-distilled SFT checkpoint to estimate their old log-probabilities. This unifies prefix learning and continuation learning within the same policy-optimization form. Experiments on TextCraft, BabyAI, and ALFWorld show that Prefix-GRPO improves small-model agents over distillation and standard RL baselines, while ablations show that replay alone is insufficient without explicit prefix-token optimization. The implementation and reproduction scripts are available at https://github.com/HappynessI/Prefix\_GRPO.
