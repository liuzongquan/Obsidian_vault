---
title: "Finetuning Prompt-Based Image Editor for Geometry-Consistent Room Defurnishing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34597"
tags: ["FLUX.2", "LoRA微调", "室内去家具"]
---

# Finetuning Prompt-Based Image Editor for Geometry-Consistent Room Defurnishing

用2500对带家具/空房数据微调FLUX.2的LoRA，提升单图清空家具时的几何一致性。

[阅读原文](https://arxiv.org/abs/2610.34597)

## 内容

arXiv:2610.34597v1 Announce Type: new
Abstract: Erasing all furniture from a single room image to generate its empty counterpart is valuable for XR applications such as diminished reality and virtual staging. The challenge is twofold: inpainting the furniture regions with realistic content, and doing so without distorting the room's 3D geometry. Prompt-driven image editors, such as FLUX.2, handle realism impressively, but their structural faithfulness is inferior to explicit layout conditioned inpainting. To improve geometric consistency, we propose a training recipe for finetuning a LoRA on 2,500 furnished-empty room pairs. FLUX.2 with our LoRA adaptor significantly improves geometric consistency while retaining the high texture fidelity. This single-photo inpainter can be an effective building block for depth-aware and 3D-consistent XR pipelines.
