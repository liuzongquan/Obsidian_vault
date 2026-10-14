---
title: "AdaGamma: State-Dependent Discounting for Temporal Adaptation in Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.06149"
tags: ["AdaGamma", "状态相关折扣", "强化学习"]
---

# AdaGamma: State-Dependent Discounting for Temporal Adaptation in Reinforcement Learning

提出AdaGamma学习有界状态相关折扣函数并用回报一致性目标训练，在SAC/PPO中避免TD崩溃，在连续控制基准和京东物流四周在线A/B实验中取得显著收益。

[阅读原文](https://arxiv.org/abs/2605.06149)

## 内容

arXiv:2605.06149v2 Announce Type: replace-cross
Abstract: The discount factor in reinforcement learning controls both the effective planning horizon and the strength of bootstrapping, yet most deep RL methods use a single fixed value across all states. State-dependent discounting is a natural way to adapt temporal credit assignment to local state structure, but naively learning a discount function inside deep actor--critic methods creates a self-referential target: the learned discount scales the same bootstrap term against which it is trained. Consequently, TD-error-based objectives can admit a degenerate shortcut, reducing target dependence on downstream value estimates instead of learning meaningful temporal structure. We propose \textbf{AdaGamma}, a practical framework for state-dependent discounting in deep actor--critic reinforcement learning. AdaGamma learns a bounded discount function \(\gamma\_\phi(s)\) and trains it using a return-consistency objective that matches a one-step adaptive bootstrap to a multi-step return computed with a lagged, stop-gradient reference discount. This removes the direct target manipulation path and encourages the discount to encode state-dependent value propagation. We analyze the Bellman operator induced by a fixed state-dependent discount in finite tabular MDPs, proving contraction, exact soft policy iteration, and Lipschitz sensitivity under standard boundedness assumptions. Empirically, AdaGamma integrates into SAC and PPO, avoids TD-collapse, improves continuous-control benchmarks, and achieves statistically significant gains in a four-week online A/B test on the JD Logistics platform.
