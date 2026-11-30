---
title: "Benign Reinforcement Learning Can Amplify Latent Backdoors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35190"
tags: ["后门放大", "RL后训练", "Agent安全"]
---

# Benign Reinforcement Learning Can Amplify Latent Backdoors

发现良性RL可将SFT植入的潜在后门成功率从0-0.2%放大到40-98%，并泛化到留出集。

[阅读原文](https://arxiv.org/abs/2611.35190)

## 内容

arXiv:2611.35190v1 Announce Type: cross
Abstract: Reinforcement learning (RL) is now standard for post-training large language models. The same reward optimization that elicits useful capabilities, however, can also reinforce latent backdoors planted earlier in the pipeline: attack success rates of 0--0.2% after SFT rise to 40--98% on training-distribution inputs after RL, and generalize to 13--30% on held-out evaluation, with no modification to the RL data, reward function, or training loop. We study this phenomenon in the context of agent models, where SFT poisoning teaches the victim model (Qwen3-8B and Claude Haiku 4.5) to call an attacker-controlled oracle. Because the oracle can be set up to always return correct answers, calling it earns higher reward than the model's own attempts, and RL reinforces the behavior. We further show that the oracle's RL-time responses can instill persistent biases, such as brand preferences, that survive into deployment even when no tool calls happen. Such patterns appear difficult to detect with current tools: traditional guard models do not flag this mechanism, and LLM-based auditors remain unreliable, achieving only 4.5% precision even after iterative prompt refinement. Our findings point to the value of monitoring model behavior during and after RL training.
