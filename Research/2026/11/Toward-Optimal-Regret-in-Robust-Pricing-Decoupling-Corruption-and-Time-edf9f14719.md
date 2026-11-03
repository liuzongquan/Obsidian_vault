---
title: "Toward Optimal Regret in Robust Pricing: Decoupling Corruption and Time"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.08290"
tags: ["鲁棒定价", "遗憾界", "腐化数"]
---

# Toward Optimal Regret in Robust Pricing: Decoupling Corruption and Time

给出鲁棒动态定价首个解耦腐化数C与时间T的遗憾界，已知C时为O(C+logT)，未知时为O(C+log²T)。

[阅读原文](https://arxiv.org/abs/2605.08290)

## 内容

arXiv:2605.08290v2 Announce Type: replace-cross
Abstract: We design the first regret guarantees for robust dynamic pricing that decouple the dependence on the corruption $C$ and the time horizon $T$. In dynamic pricing, a seller with unlimited supply of a good interacts with a stream of buyers over \( T \) rounds, with the goal of maximizing revenue. At each round $t$, the seller posts a price $p\_t$, and the buyer purchases the good only if their unknown valuation $v^\star$ exceeds this price. The seller observes only the binary feedback $\mathbb{I} \left\{ p\_t \leq v^\star \right\}$, indicating whether a sale occurred. In the \emph{robust} pricing setting, a malicious adversary is allowed to corrupt this feedback in at most $C$ rounds. Even if the learner knows the corruption $C$, the best known regret bound is $\mathcal{O}(C\log\log T)$ by Gupta et al. [2025]. This leaves as an open problem to ``decouple'' the dependence on $C$ and $T$. In this work, we resolve this open problem. In particular, we develop a robust variant of binary search that achieves regret $\mathcal{O}(C+\log T)$ when the corruption $C$ is known and $\mathcal{O}(C+\log^2 T)$ when the corruption is unknown.
