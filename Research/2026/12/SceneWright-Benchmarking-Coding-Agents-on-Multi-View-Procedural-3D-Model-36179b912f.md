---
title: "SceneWright: Benchmarking Coding Agents on Multi-View Procedural 3D Modeling of Outdoor Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40692"
tags: ["SceneWright", "编程Agent", "3D建模"]
---

# SceneWright: Benchmarking Coding Agents on Multi-View Procedural 3D Modeling of Outdoor Scenes

发布SceneWright，评测编程Agent从多视角图像生成户外3D场景，含100个Blender任务。

[阅读原文](https://arxiv.org/abs/2611.40692)

## 内容

arXiv:2611.40692v1 Announce Type: new
Abstract: Can a coding agent reconstruct an outdoor scene in code from calibrated views? We study multi-view procedural 3D modeling, in which an agent writes Blender code to build class-labeled entities in the metric frame of posed cameras. Existing evaluations fall short in this setting: scoring 2D rendered views can hide flawed 3D geometry, while aligning predicted meshes to ground truth leaves pose and scale untested. We introduce SceneWright, a benchmark of 50 script-built outdoor scenes paired with exact Blender ground truth. Each scene is posed as both a sparse-view image task and a dense survey-video task, for 100 tasks in total. Submitted scenes are scored directly against ground truth across four dimensions: layout, semantic composition, and geometric and visual fidelity. We test 11 models, each under its vendor CLI and under OpenCode, for 22 configurations. Our results show that the underlying model largely dictates the performance tier, while the effect of the agent harness varies from model to model, and higher token spend does not translate to better reconstructions. Agents differ far more in metric structure than in surface appearance, and under the current interface they gain little from a dense survey video over sparse views, using under 1% of its frames. Finally, turning the inspection, iterative refinement, and photogrammetric practices of top-performing agents into harness skills lifts two weaker models without weight updates, pointing to the harness as a lever worth exploring.
