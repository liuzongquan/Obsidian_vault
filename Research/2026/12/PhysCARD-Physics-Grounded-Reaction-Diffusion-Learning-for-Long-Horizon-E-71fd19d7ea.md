---
title: "PhysCARD: Physics-Grounded Reaction-Diffusion Learning for Long-Horizon Electrophysiology Simulation in Cardiac Digital Twins"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39819"
tags: ["PhysCARD", "心脏仿真", "物理约束"]
---

# PhysCARD: Physics-Grounded Reaction-Diffusion Learning for Long-Horizon Electrophysiology Simulation in Cardiac Digital Twins

提出物理约束的反应扩散图网络做长时程电生理仿真，RMSE降至4.52mV，较openCARP加速168倍。

[阅读原文](https://arxiv.org/abs/2611.39819)

## 内容

arXiv:2611.39819v1 Announce Type: cross
Abstract: Cardiac digital twins require efficient, patient-specific electrophysiology (EP) simulations, but conventional numerical solvers are computationally expensive for repeated evaluations. Neural surrogates offer a promising alternative, yet mainly predicting activation-time maps only or operating on simplified geometries. In this study, we propose PhysCARD, a physics-grounded reaction-diffusion graph network for efficient long-horizon EP simulation. Following operator splitting, PhysCARD learns cellular excitation and recovery through a rest-anchored reaction module and spatial electrical propagation through a physics-encoded diffusion module, preserving key physical properties including the resting equilibrium, balanced electrical fluxes, and scar insulation. A staged learning strategy further improves the accuracy and stability of coupled reaction-diffusion dynamics. Experiments on MRI-derived biventricular meshes from post-infarction patients demonstrated that physics-informed loss regularization reduced the rollout transmembrane-potential RMSE of a graph network from 20.9 to 16.1 mV, while PhysCARD further reduced it to 4.52 mV. PhysCARD achieved activation- and repolarization-time errors of 1.23 and 3.71 ms, respectively, without spurious re-excitation. It also generalized to an unseen mesh resolution exceeding one million nodes and achieved up to 168-fold acceleration over openCARP. These results demonstrate that incorporating physical constraints into neural network architectures enables accurate, efficient, and physically consistent EP simulation in digital twins. The code will be released publicly upon acceptance of the manuscript for publication.
