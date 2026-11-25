---
title: "Support2Sim: Visually Faithful Real2Sim with Stable Object Supports"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32727"
tags: ["Support2Sim", "Real2Sim", "支撑关系"]
---

# Support2Sim: Visually Faithful Real2Sim with Stable Object Supports

提出Support2Sim从单张RGB重建可仿真场景，推断支撑图并优化物体位姿稳定性。

[阅读原文](https://arxiv.org/abs/2611.32727)

## 内容

arXiv:2611.32727v1 Announce Type: cross
Abstract: Reconstructing a scene for physics simulation requires recovering its spatial layout and the support relationships that govern its behavior. We present Support2Sim, a Real2Sim system that reconstructs simulation-ready scenes from a single RGB image. Our design objective is to maximize source fidelity, support realization, and stability within a practical time budget for scene generation. Support2Sim infers a support graph, which a contact-guided pose initializer uses to propose poses for objects with multiple supports. The initializer generates and ranks candidates by geometric fit and source-image agreement. A coarse-to-fine refiner allocates a fixed search budget across supported objects and evaluates pose updates with physics rollouts. After an accepted update, it searches from the new pose at a finer translation and rotation scale. We benchmark our method on 50 scenes spanning four datasets. Compared with the strongest baseline, Support2Sim improves source-mask IoU after 10 seconds by 21.4 pp, realizes 87.1% versus 73.2% of intended supports, and reduces mean object drift from 79.6 to 45.3 mm. See our project page at https://support2sim.github.io for more details.
