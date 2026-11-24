---
title: "WeaveVLA: 3D Relational Grounding for Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31126"
tags: ["WeaveVLA", "3D关系建模", "LIBERO-Plus"]
---

# WeaveVLA: 3D Relational Grounding for Vision-Language-Action Models

提出WeaveVLA，用任务条件稀疏图建模3D关系并跨观测维护，LIBERO-Plus成功率由74.9%升至82.0%。

[阅读原文](https://arxiv.org/abs/2611.31126)

## 内容

arXiv:2611.31126v1 Announce Type: cross
Abstract: Vision-language-action (VLA) models leverage pretrained vision-language representations for instruction-conditioned robot control, yet their understanding of task-relevant 3D relations and how these relations evolve during manipulation remains largely implicit. To address this challenge, we introduce \textbf{WeaveVLA}, a framework that enhances VLA action generation by explicitly modeling task-relevant relative 3D relations and maintaining relational context across observations. WeaveVLA employs a task-conditioned sparse graph neural network to encode relative 3D relations among objects, the gripper, and nearby references. Pair-specific recurrent edge states integrate geometric evidence across observations to maintain evolving spatial context. A learned-query readout summarizes the updated graph representations into compact relational tokens, which condition the action expert alongside the original vision-language context. An auxiliary geometry reconstruction objective further encourages spatial structure preservation. We instantiate WeaveVLA on StarVLA-GR00T and $\pi\_{0.5}$, achieving over 98\% average success on LIBERO with both backbones. On LIBERO-Plus, WeaveVLA improves success from 74.9\% to 82.0\% and from 85.7\% to 87.8\%, respectively, with additional improvements on CALVIN D$\rightarrow$D. On three real-world tasks, the StarVLA-GR00T-based variant improves average success from 55.6\% to 70.0\% under standard conditions and from 33.3\% to 53.3\% under OOD perturbations, surpassing the $\pi\_{0.5}$ baseline in both settings.
