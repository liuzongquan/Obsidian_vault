---
title: "Cancellation-Free Constrained SquareCB for Safe Controller Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21880"
tags: ["SquareCB", "约束赌博机", "控制器选择"]
---

# Cancellation-Free Constrained SquareCB for Safe Controller Selection

提出无抵消约束的SquareCB变体，在四旋翼与楼宇控制中违规量比基线低6-9倍。

[阅读原文](https://arxiv.org/abs/2611.21880)

## 内容

arXiv:2611.21880v2 Announce Type: replace-cross
Abstract: We study constrained contextual bandits, in which a learner chooses one of $K$ actions in each round to minimize loss while keeping the expected cost of its play below a budget. Existing reductions to online regression weight the cost by a Lagrange multiplier learned from past constraint residuals, so slack in some rounds can offset violations in others. We instead run SquareCB proposed in \citep{foster2020beyond} with a rectified weight on the cost: it is zero when the estimated cost is within the budget, and otherwise just large enough to bring it back to the budget. Under realizability and Slater's condition with margin $\delta$, the algorithm attains regret $O(\sqrt{KT\,\mathrm{Reg}\_{\mathsf{Sq}}(T)}/\delta)$ and cancellation-free violation $\sum\_t(V\_c^{p\_t}-b)^+=O(\sqrt{KT\,\mathrm{Reg}\_{\mathsf{Sq}}(T)})$, where $\mathrm{Reg}\_{\mathsf{Sq}}$ is the error of the regression oracle. The same bounds hold when the budget must be met in every context, potentially adversarially chosen contexts. In controller selection for a safe-control-gym quadrotor and a BOPTEST building, the violation is 6 to 9 times lower than that of primal-dual and virtual-queue baselines, with a lower or comparable regret.
