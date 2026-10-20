---
title: "Ropedia W0: Scaling Loco-Manipulation World Models across Embodiments with Human Experience"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26855"
tags: ["Ropedia W0", "世界模型", "跨具身"]
---

# Ropedia W0: Scaling Loco-Manipulation World Models across Embodiments with Human Experience

提出跨人类与机器人的第一视角移动操作世界模型Ropedia W0，含1.3万小时数据与新基准。

[阅读原文](https://arxiv.org/abs/2610.26855)

## 内容

arXiv:2610.26855v1 Announce Type: new
Abstract: World models enable embodied agents to anticipate action consequences, yet jointly modeling locomotion and manipulation across diverse embodiments remains challenging due to heterogeneous action spaces and limited multimodal supervision. We present Ropedia W0, the first egocentric loco-manipulation world foundation model spanning humans and robots with diverse embodiments. We curate Xp-Data, comprising 10k hours of egocentric human data and 3k hours of robot data with unified multimodal annotations and systematic quality control. A unified kinematic representation encodes locomotion through camera poses and manipulation through projected skeletons, with robot skeletons combining embodiment-specific forward kinematics with extensive manual keypoint annotation and correction. We also introduce Xp-Teleop, a long-horizon loco-manipulation benchmark based on high-quality dexterous humanoid teleoperation data. Evaluations demonstrate state-of-the-art performance across five cross-embodiment benchmarks (DreamDojo, $\Psi\_0$, $\omega$-HOME, Xp-Teleop, and AgiBot) and on held-out human egocentric video, from zero-shot inference to few-shot and full-data post-training. Scaling human pre-training data improves performance on both human and robot evaluations. After distillation, our model supports real-time, minute-long rollouts, enabling live VR interaction. Applications in policy evaluation, model-based planning, and world-action modeling further demonstrate the model's utility for embodied decision-making.
