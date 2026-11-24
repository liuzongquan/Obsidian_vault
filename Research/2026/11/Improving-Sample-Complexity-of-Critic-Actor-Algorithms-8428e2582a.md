---
title: "Improving Sample Complexity of Critic-Actor Algorithms"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.04189"
tags: ["Critic-Actor", "样本复杂度", "两时间尺度"]
---

# Improving Sample Complexity of Critic-Actor Algorithms

改进critic-actor算法学习率，将样本复杂度从O(ε^-(2+δ))降至O(ε^-2)，并给出有限时间分析。

[阅读原文](https://arxiv.org/abs/2510.04189)

## 内容

arXiv:2510.04189v2 Announce Type: replace-cross
Abstract: There has been significant research activity on studying the theoretical convergence guarantees (both asymptotic and non-asymptotic) for actor-critic (AC) algorithms. In a couple of recent papers, two-timescale critic-actor algorithms have been proposed where the role of the actor and critic is reversed, resulting in the algorithm mimicking value iteration as opposed to policy iteration. Finite time analysis has been carried out for a two-timescale critic-actor (CA) algorithm with function approximation and a sample complexity of $\mathcal{O}(\epsilon^{-(2+\delta)})$ is obtained for some $\delta>0$ that is a function of the separation between the two step sizes. In this paper, we obtain improved sample complexity of $\mathcal{O}(\epsilon^{-2})$ that had previously been achieved only by the single-timescale actor-critic algorithm. We propose modified learning rates for the actor and critic recursions that result in the improved sample complexity of the algorithm. This we obtain after weakening a key assumption in prior work. The sample complexity we obtain is the best so far reported in the literature for any multi-scale actor-critic or critic-actor algorithm. While the single-timescale actor-critic algorithm also achieves this sample complexity, it has been pointed out in prior work that this algorithm is not guaranteed to be asymptotically stable almost surely unlike our algorithm since we use a timescale separation for the critic and the actor. We additionally fully perform a finite-time analysis of the constrained natural critic-actor algorithm using the modified learning rates and also obtain a sample complexity bound of $\mathcal{O}(\epsilon^{-2})$. We further show the results of experiments on different Gym and Safety-Gym environments where our algorithms are found to show good performance and are competitive in comparison to other well-known algorithms.
