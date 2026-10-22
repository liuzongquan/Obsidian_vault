---
title: "PhyMo: Learning Physical Dynamics with Accurate and Continuous Motion from Multi-View Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29107"
tags: ["PhyMo", "动态3D重建", "多视角视频"]
---

# PhyMo: Learning Physical Dynamics with Accurate and Continuous Motion from Multi-View Videos

PhyMo用运动感知轨迹表示与连续运动演化模块从多视角视频中恢复几何、外观与物理运动状态。

[阅读原文](https://arxiv.org/abs/2610.29107)

## 内容

arXiv:2610.29107v1 Announce Type: new
Abstract: Recovering dynamic 3D scene geometry, appearance, and the physical motion states that govern scene evolution from multi-view videos is important yet challenging. A key difficulty is that appearance can be deceptive. Under rendering supervision alone, a model may fit the observed images by changing color or opacity to compensate for inaccurate deformation, rather than recovering the true evolving geometry and motion. This issue is especially severe in scenes with fast or locally complex motion, where inaccurate trajectories can still produce plausible images over the observed frames, but lead to unreliable reconstruction and discontinuous future prediction. In this paper, we propose PhyMo, a framework for learning evolving dynamics from multi-view videos. We introduce a Motion-Aware Trajectory Representation that drives the model to recover accurate motion from deformation, rather than relying on appearance shortcuts to explain observed motion. On top of this, we propose a Continuous Motion Evolution module with bidirectional kinematic continuity constraint to promote temporally consistent evolution of displacement, velocity, and acceleration. Together, these designs yield geometrically faithful interpolation and continuous motion extrapolation. Experiments on four dynamic scene benchmarks demonstrate state-of-the-art performance.
