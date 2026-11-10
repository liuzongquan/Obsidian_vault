---
title: "Transformers Provably Implement In-Context Reinforcement Learning with Policy Improvement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.05755"
tags: ["上下文RL", "Transformer", "策略改进"]
---

# Transformers Provably Implement In-Context Reinforcement Learning with Policy Improvement

证明线性自注意力块可实现SARSA与actor-critic，并给出ICRL训练收敛保证。

[阅读原文](https://arxiv.org/abs/2605.05755)

## 内容

arXiv:2605.05755v2 Announce Type: replace-cross
Abstract: We investigate the ability of transformers to perform in-context reinforcement learning (ICRL), where a model must infer and execute learning algorithms from trajectory data without parameter updates. We show that a linear self-attention transformer block can provably implement policy-improvement methods, including semi-gradient SARSA and actor-critic, via explicit parameter constructions. Beyond existence, we design a teacher-mimicking training procedure, analyze its gradient-flow dynamics, and establish the first convergence guarantee in the ICRL literature: under suitable richness conditions on the training MDP distribution, gradient flow converges locally and exponentially to an optimal parameter manifold corresponding to the desired RL update. Empirically, training transformers on randomly generated tabular MDPs confirms these predictions: the learned models recover the parameter structure of our explicit constructions and, when deployed on unseen MDPs, deliver strong in-context control performance. Together, these results illuminate how transformer architectures internalize and execute classical reinforcement learning algorithms in context, bridging mechanistic understanding and training dynamics in ICRL.
