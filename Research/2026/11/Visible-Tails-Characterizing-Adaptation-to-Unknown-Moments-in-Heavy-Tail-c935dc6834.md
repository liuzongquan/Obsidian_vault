---
title: "Visible Tails: Characterizing Adaptation to Unknown Moments in Heavy-Tailed Bandits"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12140"
tags: ["重尾bandit", "分位数UCB", "可见性条件"]
---

# Visible Tails: Characterizing Adaptation to Unknown Moments in Heavy-Tailed Bandits

提出方差核心可见性条件，刻画重尾bandit在未知矩下可常数代价自适应的分布类。

[阅读原文](https://arxiv.org/abs/2611.12140)

## 内容

arXiv:2611.12140v1 Announce Type: cross
Abstract: Heavy-tailed bandit learners without moment parameters face an obstruction: the rewards that carry an arm's mean can stay unseen. We address the remaining part of a COLT open problem by characterizing the optimal-arm laws that permit adaptation to unknown moments at constant-factor cost. The condition, variance-core visibility, is one-sided and translation-invariant: the mean hidden in any rare event is at most a constant multiple of the standard error of the rewards that remain. A quantile-trimmed UCB index that knows the visibility constants attains the central-moment benchmark on this class, and no single strategy adapts across all visibility levels. The same index achieves logarithmic expected regret on every instance with a visible optimal arm and finite-mean rewards. On an explicit family with no higher moment, gap $\Delta$ and constant $A$, its logarithmic coefficient and the information lower bound are of order $\Delta^{-1}e^{A/\Delta}$, exponential in the inverse gap within one visibility class.
