---
title: "Learning Regions of Attraction for Transverse Feedback Linearization under Controller Singularities"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22286"
tags: ["吸引域", "横向反馈线性化", "控制器奇异"]
---

# Learning Regions of Attraction for Transverse Feedback Linearization under Controller Singularities

论文提出学习横向反馈线性化下受约束吸引域的方法，在独轮车与四旋翼任务上覆盖率达72.0%至83.4%。

[阅读原文](https://arxiv.org/abs/2611.22286)

## 内容

arXiv:2611.22286v1 Announce Type: new
Abstract: Transverse feedback linearization (TFL) achieves path following by exactly linearizing the error dynamics, but its controller is undefined on a singular set, such as zero speed for a unicycle or zero thrust for a quadrotor. The constrained region of attraction, the set of initial states from which the closed loop converges to the path without violating state or regularity constraints, determines where the controller can be safely activated. Exploiting the exact linear error dynamics, we show that this region is the largest forward invariant subset of the admissible set. We then decompose its state-constrained Zubov value function into an analytically known quadratic cost-to-go and a safety value function. We learn only the latter, by fitted value iteration without infinite-horizon trajectory labels. The resulting estimate combines an inner layer verified by interval branch and bound with a learned outer layer tested on samples. On a unicycle following a circle and a sinusoid and on a planar quadrotor, it covers on average 72.0%, 83.4% and 19.1% of the simulated region of attraction. In comparison, the quadratic cost-to-go and two physics-informed neural network (PINN) solvers of Zubov's equation cover at most 11.3%, 4.0% and 0.0% on average. Code and animations are available at https://gradslab.github.io/roa\_tfl
