---
title: "On Maximum Clique and Maximum Consensus Formulations in Point Cloud Registration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27275"
tags: ["最大团", "点云配准", "一致性"]
---

# On Maximum Clique and Maximum Consensus Formulations in Point Cloud Registration

理论分析点云配准中最大团与最大共识的关系，给出旋转固定时的误差界与群一致性条件。

[阅读原文](https://arxiv.org/abs/2610.27275)

## 内容

arXiv:2610.27275v1 Announce Type: cross
Abstract: Maximum clique and maximum consensus are widely used formulations for robust point cloud registration in robotics. Maximum consensus seeks one transformation that aligns as many matches as possible, while maximum clique selects matches through pairwise distance tests. Maximum clique is often used as a substitute for or an approximation to maximum consensus, with empirical evidence suggesting a close relationship. However, how closely the two formulations agree is not fully understood. We study this relationship theoretically. We show that a maximum clique can have arbitrarily large alignment error and be arbitrarily larger than the maximum consensus set at any fixed positive tolerance, and derive geometric conditions that bound this error. When rotation is fixed, we derive sharp error bounds and tests that exactly characterize maximum consensus for the translation subproblem. Finally, we study group-$k$ consistency, which tests groups of $k$ matches, and determine the smallest group sizes that guarantee alignment error bounds independent of point cloud scale and geometry. These are $d+1$ for rotations and translations and $d+2$ when reflections are allowed, in dimensions $d\ge 2$. Interactive examples and proof verification using the Lean theorem prover are available at https://ariarobotics.github.io/mc-vs-mc-registration/.
