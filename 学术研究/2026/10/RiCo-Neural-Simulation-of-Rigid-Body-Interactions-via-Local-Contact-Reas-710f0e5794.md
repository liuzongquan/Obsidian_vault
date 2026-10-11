---
title: "RiCo: Neural Simulation of Rigid-Body Interactions via Local Contact Reasoning"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 83
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12333"
tags: ["RiCo", "刚体交互", "接触推理"]
---

# RiCo: Neural Simulation of Rigid-Body Interactions via Local Contact Reasoning

提出RiCo刚体接触推理，用稀疏接触点邻域建模局部交互，MOVi基准误差降低31-35%。

[阅读原文](https://arxiv.org/abs/2610.12333)

## 内容

arXiv:2610.12333v1 Announce Type: cross
Abstract: Accurate simulation of rigid-body interactions is essential for predictive physical world models. Despite recent progress in modeling object dynamics, capturing how local contacts between surfaces shape object motion remains challenging. While end-to-end world models predict interactions across entire scenes or objects, in practice, rigid-body contact is inherently local, and only nearby surfaces can directly exchange contact forces. Motivated by this observation, we introduce Rigid-body Contact Reasoning (RiCo), which represents interactions between objects through sparse neighborhoods of contact surface points. RiCo combines each point's state with the relative geometry, motion, and physical properties of nearby surfaces, then reasons across the object's points to determine how these local contacts jointly affect its motion. By confining cross-object reasoning to nearby surfaces while propagating contact information within each rigid body, RiCo retains fine-grained interaction details without the cost of modeling every pair of scene points. Such properties enable RiCo a higher accuracy and contact fidelity. Experiments on MOVi-benchmark demonstrate that RiCo reduces 100-frame position and orientation errors by 31-35% and approximately 38%, respectively, compared with baselines. Moreover, RiCo achieves high contact fidelity, with ground-truth-relative penetration-time and mean-depth differences of 11.0% and 2.22 mm, respectively. RiCo further generalizes zero-shot from small-scale training scenarios to scenes containing 270 objects. Our real-world multi-ball collision experiments further provide preliminary evidence of sim-to-real transfer.
