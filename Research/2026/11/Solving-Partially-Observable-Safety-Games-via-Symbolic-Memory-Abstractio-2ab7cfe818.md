---
title: "Solving Partially Observable Safety Games via Symbolic Memory Abstractions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36583"
tags: ["安全博弈", "符号记忆抽象", "Verena"]
---

# Solving Partially Observable Safety Games via Symbolic Memory Abstractions

针对部分可观测安全博弈，先推断符号记忆抽象再在其上求解完美信息博弈，原型工具Verena在30个无人机与机器人基准上解出29个。

[阅读原文](https://arxiv.org/abs/2611.36583)

## 内容

arXiv:2611.36583v1 Announce Type: new
Abstract: Partially observable safety games formalize reactive synthesis problems in which a program must make safe choices despite having incomplete information about the underlying state. In such games, correctness often depends not only on the current observable state, but also on past observations. This makes strategy synthesis very challenging, particularly in symbolic settings with infinite state and action spaces.
This paper presents a new algorithm for synthesizing winning strategies for such games. A key idea is to algorithmically separate what to remember from how to act. To this end, our algorithm first performs generalization from bounded executions to infer a candidate symbolic memory abstraction that a successful strategy should use. Such an abstraction consists of a set of variables, along with an interpretation of those variables in terms of the latent state. With this abstraction in place, the second phase of the algorithm then constructs a perfect information game over memory values, which can be solved via symbolic fixpoint computation to obtain both the action policy and a suitable memory-update function.
We implemented this approach in a prototype tool called Verena and evaluated it on 30 benchmarks drawn from UAV and descent control, robotics, and congestion control. These benchmarks involve both continuous state variables arising from system dynamics and infinite action spaces arising from real-valued control choices. Although these benchmarks are beyond the scope of existing general-purpose methods, Verena solves 29 of the 30 instances, either by synthesizing a winning strategy or proving unrealizability, with a median solving time of 15.6 seconds. Furthermore, on finite-action variants where comparison with prior work is possible, Verena solves more instances and scales better as the action space grows.
