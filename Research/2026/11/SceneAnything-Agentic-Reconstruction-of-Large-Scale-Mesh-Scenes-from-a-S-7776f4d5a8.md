---
title: "SceneAnything: Agentic Reconstruction of Large-Scale Mesh Scenes from a Single Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25340"
tags: ["SceneAnything", "智能体重建", "Blender程序"]
---

# SceneAnything: Agentic Reconstruction of Large-Scale Mesh Scenes from a Single Video

用软件框架协调智能体与视觉模型编写参数化Blender程序，从单视频重建可编辑网格场景并在100个场景上评测。

[阅读原文](https://arxiv.org/abs/2611.25340)

## 内容

arXiv:2611.25340v1 Announce Type: new
Abstract: Reconstructing an editable 3D scene from video requires matching visible structure while plausibly completing unseen surfaces. Agents can write scene-construction programs, but direct reconstruction attempts often produce errors in layout, scale, and lighting. We introduce SceneAnything, an automated system for reconstructing mesh scenes from real and generated videos, enabling text-to-scene construction when paired with video generation. A software harness coordinates agents, pretrained vision models, and graphics tools through an explicit reconstruction protocol. Shared camera, depth, and segmentation estimates ground component construction: a scene-owner agent plans the environment and briefs authors, who write parameterized Blender programs. A visibility- and fit-based level-of-detail rule selects the construction level, while unseen regions are completed and marked as inferred. Assembled scenes use fitted lighting and supported motion, and revisions undergo programmatic checks and independent visual comparisons. Accepted programs and lessons are reused across scenes. We evaluate on 100 scenes; subset comparisons show improved original-view fidelity over direct-agent reconstruction and higher novel-view content similarity than the compared video-to-3D methods. We will release the harness, agent instructions, reusable libraries, and scenes.
