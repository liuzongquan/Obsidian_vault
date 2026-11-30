---
title: "Reflected Proximal Dynamics for Accelerated High-Accuracy Log-Concave Sampling and Beyond"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.16248"
tags: ["近端采样", "反射动力学", "采样加速"]
---

# Reflected Proximal Dynamics for Accelerated High-Accuracy Log-Concave Sampling and Beyond

提出反射近端动力学，将方向持续性引入近端采样，在强对数凹目标下取得O(κ^(1/2)d^(1/4))量级的oracle查询复杂度。

[阅读原文](https://arxiv.org/abs/2610.16248)

## 内容

arXiv:2610.16248v2 Announce Type: replace-cross
Abstract: We study sampling from $\pi(x)\propto\mathrm e^{-V(x)}$ on $\mathbb R^d$. The proximal sampler preserves $\pi$ exactly and recovers overdamped Langevin dynamics in the small-step limit, but its Gaussian resampling step discards directional information, whereas underdamped Langevin dynamics accelerates exploration through momentum. We introduce reflected proximal dynamics, which brings directional persistence into proximal sampling by combining an exact reflection of the auxiliary variable, conditional kinetic transport, and controlled refreshment. We develop two realizations: a flux-resampled underdamped half-turn using temporary momentum and a persistent-momentum quarter-turn that carries momentum across iterations and invokes the restricted Gaussian oracle only on rare refresh steps. For smooth, strongly log-concave targets with condition number $\kappa$, both methods achieve total variation error $\varepsilon$ using $\widetilde O(\sqrt{\kappa}d^{1/4})$ expected oracle queries from a constant-$\chi^2$ warm start, and $\widetilde O(\kappa^{6/7}d^{1/4})$ queries end-to-end when combined with an optimized coarse-step proximal warm-up, both with polylogarithmic dependence on $1/\varepsilon$. Finally, strong log-concavity is not essential to the mechanism: under a Poincar\'e inequality with gap $m$ and $-KI\preceq\nabla^2V\preceq\beta I$, both realizations retain their warm-start guarantee in $\widetilde O(\sqrt{\beta/m}\sqrt{1+K/m}\,d^{1/4})$ expected oracle queries.
