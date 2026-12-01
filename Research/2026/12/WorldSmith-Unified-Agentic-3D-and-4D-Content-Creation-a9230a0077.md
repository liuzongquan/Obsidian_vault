---
title: "WorldSmith: Unified Agentic 3D and 4D Content Creation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38609"
tags: ["WorldSmith", "3D生成", "Blender智能体"]
---

# WorldSmith: Unified Agentic 3D and 4D Content Creation

提出围绕可执行Blender程序的智能体框架，统一资产编辑、绑定动画与3D/4D场景生成五类任务并取得最佳指标。

[阅读原文](https://arxiv.org/abs/2611.38609)

## 内容

arXiv:2611.38609v1 Announce Type: new
Abstract: Creating usable 3D and 4D content requires more than generating geometry: assets must be edited without damaging existing content, articulated motion must respect a rig, and objects must retain their identities when assembled into scenes. These operations are typically addressed by separate models and workflows. We present a unified agentic framework that organizes them around executable Blender programs and visual feedback. A vision-language agent authors code, invokes specialist tools, inspects rendered outcomes, and revises explicit assets within a shared execution environment, without task-specific agent training. Task-specific execution harnesses make this loop concrete: asset editing couples local operations on the original mesh with an issue ledger, candidate-bound evidence, and source-preservation checks; animation operates on native rigs; and scene creation separates layout reasoning from detailed asset generation. The same architecture supports five tasks spanning 3D asset editing, surface emission, rig-based animation, and 3D/4D scene generation. Across five tasks, our framework achieves the best reported results on key metrics for editing, emission generation, animation, and scene reconstruction.
