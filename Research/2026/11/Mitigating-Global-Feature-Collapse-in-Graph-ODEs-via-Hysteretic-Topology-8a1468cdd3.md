---
title: "Mitigating Global Feature Collapse in Graph ODEs via Hysteretic Topology Evolution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.24293"
tags: ["图ODE", "拓扑演化", "特征坍缩"]
---

# Mitigating Global Feature Collapse in Graph ODEs via Hysteretic Topology Evolution

指出正扩散图ODE存在单稳陷阱，提出迟滞拓扑演化机制以缓解全局特征坍缩。

[阅读原文](https://arxiv.org/abs/2604.24293)

## 内容

arXiv:2604.24293v2 Announce Type: replace-cross
Abstract: Graph neural ordinary differential equations provide continuous-time propagation on graphs, but their long-time behavior is largely determined by the asymptotic structure of the mixing operator. We show that diffusion-style Graph ODEs with positive irreducible mixing face a \emph{monostability trap}, where node features converge to a rank-one consensus subspace. This reveals a structural limitation of positive diffusion-style continuous graph propagation: within this consensus class, exact long-time avoidance requires changing the effective support; otherwise, smooth suppression should be interpreted as finite-horizon or metastable mitigation. We address this by introducing a \emph{hysteretic mechanism} for topology evolution, where candidate edges carry latent bistable potentials in a double-well landscape. A node-feature-conditioned force field evolves these potentials, and a smooth sigmoid gate converts them into differentiable propagation weights. We prove global consensus under the stated mixing assumptions and block-wise consensus under idealised support separation. For consensus-form dynamics, we further establish a finite-horizon perturbation bound under small cross-block leakage, and empirically evaluate the resulting nonlinear HGODE on node- and graph-level benchmarks.
