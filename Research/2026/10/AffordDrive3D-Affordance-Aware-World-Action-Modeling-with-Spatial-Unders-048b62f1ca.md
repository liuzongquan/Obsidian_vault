---
title: "AffordDrive3D: Affordance-Aware World-Action Modeling with Spatial Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11060"
tags: ["AffordDrive3D", "可供性", "NAVSIM"]
---

# AffordDrive3D: Affordance-Aware World-Action Modeling with Spatial Understanding

提出AffordDrive3D，在VLM骨架上联合预测可行驶区域、碰撞关键区域与未来几何，在NAVSIM上取得91.3 PDMS与89.9 EPDMS。

[阅读原文](https://arxiv.org/abs/2610.11060)

## 内容

arXiv:2610.11060v2 Announce Type: replace-cross
Abstract: World-action models have recently improved autonomous driving by jointly learning future scene prediction and trajectory generation. Most existing approaches model the future primarily through RGB appearance, and recent works have begun to incorporate geometric prediction to improve spatial understanding. However, dense geometry describes the spatial layout of the entire scene without indicating which parts are most relevant to the ego vehicle's action. For driving, the model must also identify and anticipate where it can safely move and which regions may pose collision risks. Jointly modeling action-relevant regions and future geometry can provide the policy with both driving-relevant cues and their corresponding spatial structure. We therefore propose AffordDrive3D, an affordance- and geometry-aware world-action model that jointly learns future action-relevant regions and spatial structure. In order to capture the scene semantics and driving context needed for driving affordance prediction, we build AffordDrive3D on a VLM backbone to forecast drivable areas and collision-critical regions that directly affect ego motion, while predicting future geometry from RGB world-model latents. On NAVSIM, AffordDrive3D achieves state-of-the-art performance with 91.3 PDMS and 89.9 EPDMS, demonstrating the effectiveness of jointly modeling future affordances and geometry for trajectory planning. Project Page: https://afforddrive3d.github.io/
