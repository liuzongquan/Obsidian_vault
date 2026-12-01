---
title: "Rethinking Mamba-3 Integration Rules"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39862"
tags: ["Mamba-3", "状态空间模型", "梯形参数"]
---

# Rethinking Mamba-3 Integration Rules

分析Mamba-3梯形参数作用机制，解释固定该参数训练代价小但事后重置代价高的原因。

[阅读原文](https://arxiv.org/abs/2611.39862)

## 内容

arXiv:2611.39862v1 Announce Type: cross
Abstract: Mamba-3 learns a trapezoidal parameter $\lambda$ that weights the previous and current state-inputs of each step. Models trained with $\lambda$ fixed at $1/2$ reach nearly the same perplexity as models that learn it. Yet resetting a selected early layer to $\lambda=1/2$ costs 9--20 points of LAMBADA accuracy in each of four released SISO checkpoints. To find where $\lambda$ can matter, we study a single-head SISO surrogate with step sizes, state transitions and $\lambda$ frozen over depth. We prove that it converges to the same causal Volterra equation for every choice of $\lambda$ as the token grid becomes dense. The proof assumes that decay and rotation build up gradually and that inputs change smoothly between adjacent tokens. In the released checkpoints, early heads with memory horizons below two tokens break both assumptions. To locate the reset cost, we split a change of $\lambda$ exactly into a current-token change on the diagonal of the structured mask and a past-token change below it. The current-token change carries almost all of the one-layer reset cost, and most of this cost sits in heads with small mean $\lambda$ and short memory horizons. The past-token change has little effect in that layer but costs 13--15 points when applied in all layers. In 187M models trained from scratch, early heads with short memory horizons put most of their weight on the previous token and keep the current-token term small. Heads that learn the current-token weight drive it near zero, while heads with this weight fixed at $1/2$ compensate by making their $B$ and $C$ projections nearly orthogonal. This compensation explains why fixing $\lambda$ before training costs little. In heads that learn this weight, the two projections end up aligned, so only the small $\lambda$ keeps the current token out. Resetting $\lambda$ to $1/2$ afterward lets it back in.
