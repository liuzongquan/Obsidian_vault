---
title: "PhysTrace: Interpretable Temporal Evaluation of Physical Consistency in Video Generative Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31429"
tags: ["PhysTrace", "物理一致性", "视频生成评测"]
---

# PhysTrace: Interpretable Temporal Evaluation of Physical Consistency in Video Generative Models

提出免训练框架PhysTrace，用MLLM生成的历史条件期望定位视频生成中的物理违例，命中率最高70.7%。

[阅读原文](https://arxiv.org/abs/2610.31429)

## 内容

arXiv:2610.31429v1 Announce Type: new
Abstract: World action models increasingly rely on pretrained video models assumed to capture physical dynamics for prediction, planning, and action generation. Existing evaluations assess plausibility, probe representations, or measure predictive surprise, but rarely identify which history-conditioned physical expectations conflict with observations. We introduce PhysTrace, a training-free framework aligning MLLM-generated, history-conditioned expectations with observed video windows to temporally localize physical violations and provide interpretable descriptions without task-specific probes or classifiers. We also introduce IntPhys2-Timing, adding violation intervals to IntPhys2. PhysTrace achieves a Hit Rate of up to 70.7% across physical principles on IntPhys2-Timing and outperforms the compared methods in overall possible-impossible discrimination accuracy on IntPhys2. Applied to reconstructed videos along the trajectories of pretrained diffusion/flow-based video models, PhysTrace reveals attribute- and noise-dependent patterns in physical violation localization, enabling interpretable physical consistency analysis across timesteps.
