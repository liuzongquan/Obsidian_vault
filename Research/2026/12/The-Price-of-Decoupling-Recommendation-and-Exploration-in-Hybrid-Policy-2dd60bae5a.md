---
title: "The Price of Decoupling Recommendation and Exploration in Hybrid Policy Identification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05912"
tags: ["策略识别", "离线加在线", "样本复杂度"]
---

# The Price of Decoupling Recommendation and Exploration in Hybrid Policy Identification

研究固定置信度策略识别中推荐与探索解耦的代价，给出解耦代价上界并设计无参数AS-U-MIR算法。

[阅读原文](https://arxiv.org/abs/2612.05912)

## 内容

arXiv:2612.05912v1 Announce Type: new
Abstract: In fixed-confidence ($\delta$) $\epsilon$-optimal policy identification, selecting a recommendation endogenously determines which alternatives must be refuted. Given $n$ free offline trajectories, standard two-stage methods commit to an offline-favored policy before online certification. Near the certification boundary $n = \lfloor L/I + \kappa\sqrt{L} \rfloor$ ($L = \log(1/\delta)$, offline rate $I$), where stochastic log-likelihood deficits dominate, we establish the exact $\sqrt{L}$-scale online episode complexity for horizon-$H$ partially covered tabular MDPs over the randomized Markov policy simplex. Through covered-face transport, zero-cost policy shifts reallocate historical evidence across failure branches, and residual-direction duality characterizes the optimal joint limit $c\_J$. Preserving asymptotic offline-score optimality (\textsc{AF}) incurs a universal \emph{price of decoupling} $1 \le c\_{\mathrm{AF}}/c\_J \le \bar{d}/I \le H\log(1/p\_{\min})/I$ (for minimum transition probability $p\_{\min}$), which simplifies to $d\_\*/d\_{\mathrm{bal}}$ under a single residual direction. We prove this ceiling is independently sharp in $\Theta(1/I)$ and $\Theta(H)$, and design parameter-free \textsc{AS-U-MIR} algorithms that match the optimal limits. Across $55{,}500$ certified trajectories, experiments confirm theoretical convergence and uncover a negative-transfer paradox: partial offline data inflates decoupled costs over $10\times$, while joint learning improves monotonically.
