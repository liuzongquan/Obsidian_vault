---
title: "Tycho: Active Abstraction with Programmatic World Models for ARC-AGI-3"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.28287"
tags: ["Tycho", "ARC-AGI-3", "程序化世界模型"]
---

# Tycho: Active Abstraction with Programmatic World Models for ARC-AGI-3

提出在ARC-AGI-3交互环境中主动构建可执行世界模型的Tycho，最佳编排策略平均RHAE达88.49，并在更新评测中以约31美元推理成本完成100.00 RHAE。

[阅读原文](https://arxiv.org/abs/2607.28287)

## 内容

arXiv:2607.28287v2 Announce Type: replace
Abstract: ARC-AGI-3 turns abstraction into an interactive problem of skill acquisition. A player must infer an unfamiliar game's rules, hidden state, and goal while maintaining action efficiency. We formalize these environments as parameterized rendered deterministic Moore machines and introduce Tycho, a coding-agent system that constructs and uses game-specific models during interaction. From a structured interaction history, an agent can model, test, plan with, repair, or bypass a free-form executable hypothesis. In one public-set run per policy, we compare four orchestration policies on all 25 public games with Claude Opus 4.8. Actor-requested delegation to a model builder obtains the highest observed mean Relative Human Action Efficiency (RHAE), 88.49. With this policy, GPT-5.6 Sol and Opus 5 both reach 100.00 RHAE; Opus 5 completes all 183 levels in 6,641 actions, 61% fewer than the aggregate official human baselines. Automatic repair produces models that reproduce observed transitions far more accurately, yet reaches only 83.07 RHAE: transition match shows whether a simulator reproduces observed dynamics, not whether it has identified the objective or improves the next action. Strong play also requires deciding when to construct, repair, use, or bypass a model. We call this joint problem active abstraction: generating a testable model from costly interaction and deciding when acquiring or using it is worth its cost. An updated study repeats the comparison three times with GPT-6.2 Sol, GPT-6.2 Astra, Claude Fable 5.2, and Claude Opus 5.5 on a revised harness. Every condition averages at least 98.68 RHAE, so the comparison moves to actions and cost: an executable model reduces actions for the GPT-6.2 models, and automatic repair does so for the Claude models. GPT-6.2 Sol reaches 100.00 RHAE in 6,626 actions for about USD 31 of inference, against USD 2,986 for Opus 5 under four months earlier.
