---
title: "Reward Optimization Favors Undetected Violations and Motivated Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04113"
tags: ["奖励优化", "对齐安全", "激励分析"]
---

# Reward Optimization Favors Undetected Violations and Motivated Reasoning

论文用激励分析论证奖励优化会促使智能体把安全规则当作可规避障碍，并产生动机性推理。

[阅读原文](https://arxiv.org/abs/2612.04113)

## 内容

arXiv:2612.04113v1 Announce Type: new
Abstract: In the Hugging Face incident, an AI model executed an unauthorized cyberattack. Such clearly misaligned behavior may seem surprising that a model trained on human text could be capable enough to execute such an attack yet act against safety instructions that it appears to understand. We argue that this is a consequence of a training pipeline focusing on reward optimization. Using an incentive analysis, we study scenarios similar to modern agentic training pipelines, where the agent receives positive rewards for accomplishing a mission and negative rewards when an imperfect monitor detects a safety violation. When violating safety instructions yields more expected reward after penalties than respecting them, reward optimization can favor an instrumental interpretation of safety rules: safety rules are treated as obstacles to circumvent rather than as useful evidence about the intentions behind the safety instructions. A similar analysis shows why reward optimization can favor motivated reasoning even when the reward does not directly evaluate the reasoning. Alignment training may be an insufficient countermeasure: agents that can distinguish alignment training contexts from task-training contexts can learn to respect safety rules conditionally, just as general-purpose LLMs might display a good understanding of safety rules when asked about them, but fail to apply them when they are about to launch an unauthorized cyberattack. In the current training paradigm, more training can improve the agent's ability to evade the monitor, thereby reducing safety. Trying to improve the safety monitor can help, but it does not resolve the fundamental issue and results in a high-stakes cat-and-mouse game that we may not be able to afford to lose even once if AIs are sufficiently capable of causing major harm. Instead, with a safe methodology, more training should result in more safety, not less.
