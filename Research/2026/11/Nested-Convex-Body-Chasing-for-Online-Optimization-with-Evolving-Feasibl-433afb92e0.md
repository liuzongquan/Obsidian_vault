---
title: "Nested Convex-Body Chasing for Online Optimization with Evolving Feasible Sets"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.29074"
tags: ["在线优化", "凸体追逐", "遗憾界"]
---

# Nested Convex-Body Chasing for Online Optimization with Evolving Feasible Sets

论文研究嵌套收缩可行域的在线优化，用嵌套凸体追逐器分离损失控制与几何移动，给出新遗憾界与移动量界并证明二维下界最优。

[阅读原文](https://arxiv.org/abs/2608.29074)

## 内容

arXiv:2608.29074v2 Announce Type: replace
Abstract: We study online optimization with nested shrinking feasible regions in two settings: convex optimization with nested evolving feasible sets (CONES) and adversarial constrained online convex optimization (COCO). Our algorithms separate loss control from geometric movement: constrained minimizers and cumulative-loss tests preserve regret guarantees, while a deterministic resettable nested convex-body chaser limits movement.
For CONES with a $G$-Lipschitz, $\mu$-strongly convex objective on a diameter-$D$ domain, we chase intersections of the current feasible set with adaptive objective sublevel sets. Using the Euclidean chasing ratio $O(\sqrt{d\log(1+d)})$, we obtain nonpositive regret at every prefix and movement $O(\sqrt{d\log(1+d)\,GD\log(eT)/\mu})$. The bound adapts to the increase in the constrained optimum value. In dimension two, with all other parameters fixed, every randomized algorithm with terminal expected regret $O(T^\beta)$, $\beta<1$, suffers $\Omega(\sqrt{\log T})$ expected movement on some deterministic nested sequence, proving optimal horizon dependence. Under linear growth away from the constrained minimizer set, Steiner-point tracking yields movement independent of $T$.
For general convex COCO, one-step-delayed chasing with regularized-leader resets gives regret $O(G\_fD\sqrt{d\log(1+d)T})$ and cumulative constraint violation $O(G\_gD\sqrt{d\log(1+d)T})$. For strongly convex losses, both are $O(d\log(1+d)\log(eT))$ when other parameters are fixed. These reductions replace the $O(d^{d/2})$ projection-path factor in prior analyses by the polynomial dimension dependence of Euclidean nested convex-body chasing.
