---
title: "Finite-Time Analysis of Importance-Corrected Momentum Actor-Critic over a Markovian Trajectory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.33477"
tags: ["Actor-Critic", "收敛分析", "动量优化"]
---

# Finite-Time Analysis of Importance-Corrected Momentum Actor-Critic over a Markovian Trajectory

在单条马尔可夫轨迹上分析重要性修正动量Actor-Critic的有限时间收敛，给出策略梯度偏差与瞬态阶的界，覆盖Muon型actor与AdaNorm。

[阅读原文](https://arxiv.org/abs/2610.33477)

## 内容

arXiv:2610.33477v2 Announce Type: replace-cross
Abstract: We analyze importance-corrected momentum actor-critic methods on a single continuing Markovian trajectory. Each policy collects $T$ transitions starting where the previous frame ended. A ridge-regularized pathwise least-squares temporal-difference critic fitted by Newton-Schulz inversion on one frame supplies value estimates for the next. Under uniform mixing and bounded, Lipschitz policy scores, the policy-gradient bias splits into a stationary-to-discounted visitation mismatch and a frame bias. In the momentum tracking error, the mismatch telescopes to a single term at the current policy and can leave a nonzero error floor. With the starting state and critic fixed, both the magnitude of the frame bias and its Lipschitz constant with respect to the policy parameters are $\mathcal{O}(T^{-1})$. For fixed $T$ and the prescribed schedules, the bounds on the expected policy-gradient norm averaged over $K$ updates have transients of order $\mathcal{O}(K^{-1/3})$ for normalized steps and $\mathcal{O}(K^{-1/4})$ for unnormalized steps, with constants depending on $T$. The analysis covers a Muon-type actor, normalized and unnormalized stochastic gradient descent with momentum, and stabilized AdaNorm. For an $m\times n$ momentum matrix, $\mathcal{O}(\log(1+\min\{m,n\}))$ Newton-Schulz orthogonalization recursions retain a constant fraction of the exact polar step's inner product with the momentum.
