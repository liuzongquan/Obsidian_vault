---
title: "LocateAnyMesh: Grounding 3D Mesh Queries in 2D Images with Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11692"
tags: ["LocateAnyMesh", "3D网格查询", "视觉语言模型"]
---

# LocateAnyMesh: Grounding 3D Mesh Queries in 2D Images with Vision-Language Models

把纹理网格编码为提示token，LAM-Select无需渲染查询视图即可在真实图像与BOP YCB-V上提升定位效果。

[阅读原文](https://arxiv.org/abs/2611.11692)

## 内容

arXiv:2611.11692v1 Announce Type: cross
Abstract: Textured 3D meshes specify object geometry and appearance, making them a natural query for finding a particular asset in an image. We introduce LocateAnyMesh, a vision-language model that uses the mesh itself as part of its prompt. A frozen 3D encoder maps colored surface points to a compact token sequence, which a learned connector places alongside image and instruction tokens. We evaluate two grounding models with PPAT mesh tokens: LAM-Select selects image-region proposals, while LAM-Direct predicts coordinates directly. Neither requires rendered query views or view-template matching. New objects require a single encoder pass and no object-specific fine-tuning. LAM-Select improves localization on the reported real-image suites and the official BOP YCB-V evaluation. Secondary experiments compare mesh encoders, and a LAM-Direct study isolates surface color. A single-seed LAM-Select continuation supplies pointing and mesh-only description evidence without replacing the reported localization model. The results support mesh tokens as a query representation, with remaining limitations in presence decisions, identity binding, proposal coverage, and descriptive fidelity.
