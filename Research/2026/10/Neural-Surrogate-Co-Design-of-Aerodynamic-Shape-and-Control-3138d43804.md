---
title: "Neural-Surrogate Co-Design of Aerodynamic Shape and Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.06760"
tags: ["气动协同设计", "神经代理模型", "双层优化"]
---

# Neural-Surrogate Co-Design of Aerodynamic Shape and Control

提出梯度双层框架，用可微神经代理替换动力学模型并联合优化气动外形与控制，在固定翼滑翔任务比进化基线快约5倍。

[阅读原文](https://arxiv.org/abs/2603.06760)

## 内容

arXiv:2603.06760v2 Announce Type: replace-cross
Abstract: Control co-design jointly optimizes a robot's physical design and its controller. Existing techniques are limited in the number of model parameters and the complexity of the physical models they can handle. In this paper, we propose a gradient-based bilevel formulation that replaces the dynamics models of earlier techniques with a differentiable neural surrogate and differentiates through the trajectory optimizer using a structure-exploiting approach. We validate the framework on fixed-wing gliders, using NeuralFoil as the aerodynamic surrogate. The tasks are maximum-distance gliding, minimum-distance landing, and perching. Experiments on 2D airfoils and 3D wings show that our method runs about five times faster than a state-of-the-art evolutionary baseline. It also outperforms pipelines that optimize aerodynamic proxy metrics.
