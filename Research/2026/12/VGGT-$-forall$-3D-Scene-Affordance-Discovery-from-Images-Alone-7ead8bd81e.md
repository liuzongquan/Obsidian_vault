---
title: "VGGT-$\\forall$ : 3D Scene Affordance Discovery from Images Alone"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38954"
tags: ["VGGT-∀", "场景可供性", "RGB重建"]
---

# VGGT-$\forall$ : 3D Scene Affordance Discovery from Images Alone

提出VGGT-∀前馈框架，仅用未标定RGB图像联合重建场景几何并发现可供性，扫描辅助版本优于SceneFun3D基线。

[阅读原文](https://arxiv.org/abs/2611.38954)

## 内容

arXiv:2611.38954v1 Announce Type: new
Abstract: Scene affordances describe where and how an environment can be interacted with, yet existing methods typically rely on high-fidelity 3D scans. To solve this, we introduce VGGT-$\forall$, a feed-forward framework that jointly reconstructs scene geometry and discovers affordances from uncalibrated RGB images alone. Our key insight is that representations from 3D reconstruction provide preliminary spatial and semantic cues that can be developed into affordance predictions. We provide an affordance decoder that combines spatial localization with semantic reasoning, using surface-level supervision and cross-view consistency to recover coherent affordance instances. For scan-based evaluation, we further introduce VGGT-$\forall^\dagger$ that uses VGGT-$\forall$ predictions to guide localized segmentation. Experiments demonstrate that VGGT-$\forall$ substantially outperforms adapted baselines on image-reconstructed geometry, while VGGT-$\forall^{\dagger}$ surpasses the strongest published SceneFun3D Task 1 baseline while processing less than 20% of scan points, highlighting both accessible 3D affordance discovery and efficient scan-assisted refinement.
