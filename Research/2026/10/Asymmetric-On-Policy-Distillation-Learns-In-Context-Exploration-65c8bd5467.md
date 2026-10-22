---
title: "Asymmetric On-Policy Distillation Learns In-Context Exploration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30105"
tags: ["ASTEROID", "在线蒸馏", "探索行为"]
---

# Asymmetric On-Policy Distillation Learns In-Context Exploration

ASTEROID在策略上下文上蒸馏特权专家，11个环境中固定探索预算下收益约2倍、交互少约100倍。

[阅读原文](https://arxiv.org/abs/2610.30105)

## 内容

arXiv:2610.30105v1 Announce Type: cross
Abstract: Sequential decision-making under partial observability is difficult because agents must explore to infer hidden, task-relevant information before acting effectively. Learning such information-gathering behaviors tabula rasa via online reinforcement learning is sample-inefficient, whereas offline imitation averages expert actions across hidden states and fails to learn exploration. In this work, we propose ASTEROID, a simple and effective student--teacher supervised learning framework that can learn test-time exploration. Although a privileged expert never needs to explore, we demonstrate that a history-conditioned student can learn to do so when trained with on-policy contexts: the student first collects on-policy context under partial observability, and the privileged expert provides action labels conditioned on that context. By distilling expert actions directly conditioned on the student's on-policy history, the student learns to systematically resolve partial observability, i.e., search while uncertain and exploit once the hidden state is revealed. This enables efficient test-time exploration (similar to Bayesian posterior sampling) without incurring the impractical training-data costs of reinforcement learning. Across a diverse range of eleven different environments, including discrete exploration benchmarks, robotic manipulation, navigation, and Procgen environments, ASTEROID achieves ~2x higher returns under fixed exploration budgets, uses ~100x fewer interactions than RL baselines, and outperforms frontier models at exploration. Finally, our method transfers policies trained in simulation to vision-denied real-world robot manipulation, exhibiting efficient exploration and increasing success by +40% over standard distillation. Overall, it provides a simple yet surprisingly effective framework to learn efficient test-time exploration.
