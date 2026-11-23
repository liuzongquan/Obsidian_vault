---
title: "Delightful Policy Gradient under Distributed Friction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.20521"
tags: ["DG策略", "分布式RL", "策略梯度"]
---

# Delightful Policy Gradient under Distributed Friction

提出Delightful Policy Gradient，用优势与惊奇度乘积门控样本，在分布式摩擦下抑制失败噪声并保留成功信号。

[阅读原文](https://arxiv.org/abs/2603.20521)

## 内容

arXiv:2603.20521v3 Announce Type: replace-cross
Abstract: Distributed reinforcement learning trains on data from stale, buggy, or mismatched actors, whose actions often have high surprisal (negative log-probability) under the learner's policy. Supervised fine-tuning learns stably from such logged data, while policy gradient often does not. We trace the difference to negative learning from surprising data: rare failures can dominate finite-batch updates, while rare successes carry information the current policy would otherwise miss. The Delightful Policy Gradient (DG) separates the two by gating each term with delight, the product of advantage and surprisal, and needs no behavior probabilities. In a contaminated bandit, DG suppresses the perpendicular noise of rare failures by a factor that vanishes as the learner improves; no gate based only on learner probability can do this without also suppressing rare successes. On MNIST with stale actors, DG beats importance-weighted policy gradient given the exact behavior probabilities. On a transformer sequence task, DG often reaches an order of magnitude lower error under staleness, actor--learner probability mismatch, actor bugs, reward corruption, and rare discovery. With four frictions combined, its sample-efficiency advantage grows with sequence length. All experiments are controlled diagnostics; we do not evaluate an end-to-end distributed system.
