---
title: "Hidden Hazards: Placement-Controlled Camera Degradation and Training-Free Temporal Repair for Driving VLA Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38009"
tags: ["驾驶VLA", "相机退化", "时序修复"]
---

# Hidden Hazards: Placement-Controlled Camera Degradation and Training-Free Temporal Repair for Driving VLA Models

提出位置可控相机退化基准与免训练时序参考修复，降低危险遮挡下的碰撞率。

[阅读原文](https://arxiv.org/abs/2611.38009)

## 内容

arXiv:2611.38009v1 Announce Type: cross
Abstract: Camera degradation in driving often affects only part of the view: low sun, oncoming headlights, and lens dirt degrade one region of one camera while the rest stays clear. Existing robustness benchmarks corrupt the whole frame, conflating image degradation with occlusion of a road user. This paper introduces bench, a hazard-indexed degradation benchmark for end-to-end driving. Bench projects each annotated hazard on the driven path into the camera image, placing glare or lens occlusion either over the hazard or at a matched position away from it. Tunnel-exit overexposure, fog, and rain complete the benchmark, each with persistent and sudden onset. Experiments with three driving vision-language-action models on nuScenes show that concealing the hazard alters the plan, whereas the same degradation at a matched position leaves it unchanged. AutoVLA and Impromptu-VLA maintain or increase speed when the hazard is concealed, and AutoVLA shows a higher collision rate. Qwen-Drive slows under local degradation but shows a higher collision rate under fog. Degradation preserving clean frames in the input history has little effect on safety, and the main effects persist in real night recordings. Based on these results, this paper proposes method, a training-free temporal reference fill that detects degraded regions relative to the last clean frame, refills small regions from this reference, and substitutes the reference for frames that are largely lost. Method reduces collision rate under the conditions that degrade each planner, with no significant increase on clean input in daylight, rain, and night. On held-out scenes, a method variant with a dehazing branch achieves a lower collision rate under hazard occlusion than recent learned restoration, flare removal, and video inpainting models. A clean temporal reference is therefore an effective training-free repair for camera-based driving planners.
