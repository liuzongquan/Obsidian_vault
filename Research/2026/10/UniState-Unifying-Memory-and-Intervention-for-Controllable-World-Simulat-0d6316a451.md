---
title: "UniState: Unifying Memory and Intervention for Controllable World Simulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25414"
tags: ["UniState", "世界状态", "可控仿真"]
---

# UniState: Unifying Memory and Intervention for Controllable World Simulation

提出UniState，用统一世界状态表示同时承载空间记忆与用户干预，实现物体运动与相机轨迹的联合可控仿真。

[阅读原文](https://arxiv.org/abs/2610.25414)

## 内容

arXiv:2610.25414v1 Announce Type: new
Abstract: World models offer increasingly rich environments for exploration, yet intervening in a world while observing the consequences from freely chosen viewpoints remains challenging. We tackle these challenges by introducing UniState, a framework for controllable world simulation built on a unified world-state representation. This representation unifies spatial memory and user interventions. Users specify object motion directly within spatial memory, while independently choosing the camera trajectory from which the resulting world state is observed. This unification makes the relationship between the scene and the requested changes explicit, removing ambiguity between object motion and viewpoint change from the control specification. Crucially, specifying an intervention does not require prescribing every resulting movement: the video model can synthesize additional motion within controlled objects and plausible interactions with their surroundings. We develop training and sampling strategies that help generated videos follow the specified object motion and camera trajectory while preserving this capacity to generate responses beyond the prescribed transformations. Experiments demonstrate more accurate joint object and camera control than the existing methods, alongside qualitative evidence that intervention-induced scene changes persist across rollouts.
