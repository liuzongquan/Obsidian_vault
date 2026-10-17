---
title: "Stabilizing Extrapolation in Looped Transformers via Learned Stochastic Stopping"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.29983"
tags: ["循环Transformer", "随机停机", "长度外推"]
---

# Stabilizing Extrapolation in Looped Transformers via Learned Stochastic Stopping

将循环Transformer外推方差归因于长度与循环数伪相关，训练时随机化循环数并学习停机可显著稳定OOD表现。

[阅读原文](https://arxiv.org/abs/2606.29983)

## 内容

arXiv:2606.29983v2 Announce Type: replace-cross
Abstract: Looped Transformers, which repeatedly apply a shared transformer block, are an architecturally natural fit for variable-length algorithmic tasks. Although they can exhibit strong length generalization beyond the length of training sequences, this behavior is brittle, yielding high out-of-distribution (OOD) variance, even across well-performing in-distribution solutions. We trace this variance to the spurious correlation in simple algorithmic tasks between sequence length and number of loops. Introducing stochasticity into the number of loops during training sharply reduces OOD variance and stabilizes predictions across inference-time loop counts. To improve upon heuristic randomization schemes, we further analyze RL-Halting as a learned stochastic schedule and find that it generally improves the accuracy-stability trade-off. Across binary addition, Dyck-1, Unique Set, and Copy, learned stochastic stopping often improves this trade-off but can also stabilize a suboptimal computation. Our work suggests that "when to stop" should be treated as a training-time design choice, not merely an inference-time computation-allocation rule.
