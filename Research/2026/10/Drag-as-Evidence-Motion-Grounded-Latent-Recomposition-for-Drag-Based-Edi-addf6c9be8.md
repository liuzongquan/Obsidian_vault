---
title: "Drag as Evidence: Motion-Grounded Latent Recomposition for Drag-Based Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.36755"
tags: ["MoRe-Drag", "拖拽编辑", "隐空间重组"]
---

# Drag as Evidence: Motion-Grounded Latent Recomposition for Drag-Based Editing

提出MoRe-Drag，将像素空间形变作为运动证据注入采样轨迹，在DragBench上提升拖拽精度与语义一致性。

[阅读原文](https://arxiv.org/abs/2609.36755)

## 内容

arXiv:2609.36755v2 Announce Type: replace
Abstract: Modern image editors excel at semantic manipulation and visual synthesis, yet remain limited in precise spatial control, motivating the development of drag-based editing. However, existing drag-based methods often struggle to balance drag accuracy with natural, plausible, and intent-aligned generation. We propose MoRe-Drag, a motion-grounded drag-based editing method. Our key insight is to treat pixel-space warping as coarse motion evidence, and to inject this evidence into the generative sampling trajectory. Specifically, MoRe-Drag performs region-aware latent recomposition over refinement, inpainting, and preservation regions, coupled with stage-adaptive conditioning that progressively shifts from motion-grounded structure formation to semantic refinement. We further support a no-manual-instruction interface by adapting the MLLM-based text encoder for drag-aware instruction inference. Experiments on DragBench-SR and DragBench-DR show that MoRe-Drag substantially improves drag precision over strong base editors and achieves superior drag accuracy among SOTA drag-based methods, while delivering strong semantic consistency and visually realistic results. Project page: https://xinyu-pu.github.io/projects/more-drag/.
