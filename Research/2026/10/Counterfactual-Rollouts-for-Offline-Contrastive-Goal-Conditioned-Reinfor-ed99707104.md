---
title: "Counterfactual Rollouts for Offline Contrastive Goal-Conditioned Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14953"
tags: ["CauCRL", "反事实轨迹", "离线强化学习"]
---

# Counterfactual Rollouts for Offline Contrastive Goal-Conditioned Reinforcement Learning

针对混淆马尔可夫决策过程提出反事实转移与CauCRL方法，在混淆目标到达任务上显著提升成功率。

[阅读原文](https://arxiv.org/abs/2610.14953)

## 内容

arXiv:2610.14953v1 Announce Type: cross
Abstract: Contrastive reinforcement learning (CRL) learns goal-conditioned values by associating state--action pairs with the states subsequently reached, assuming that no unobserved variable jointly affects the recorded action and its outcome. When offline demonstrations come from a demonstrator with information hidden from the learner, this assumption fails and the critic absorbs spurious action--outcome associations. We formalize this setting with confounded Markov decision processes and introduce counterfactual transitions that separate what the data identify from what they do not; minimizing over all compatible transitions yields a worst-case occupancy that lower-bounds the true one. Causal Contrastive Reinforcement Learning (CauCRL) learns a pessimistic counterfactual transition from positive and negative offline demonstrations and trains the critic on counterfactual rollouts, substantially improving success rates over standard CRL on confounded goal-reaching tasks.
