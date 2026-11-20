---
title: "Relax Within, Balance Across: Load Balancing under Composition Shifts in Vision-Language Mixture-of-Experts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.00574"
tags: ["ReBA", "MoE负载均衡", "Qwen3-VL"]
---

# Relax Within, Balance Across: Load Balancing under Composition Shifts in Vision-Language Mixture-of-Experts

发现视觉语言MoE按模态负载抵消问题，提出ReBA使跨分辨率与图数的负载稳定。

[阅读原文](https://arxiv.org/abs/2608.00574)

## 内容

arXiv:2608.00574v2 Announce Type: replace-cross
Abstract: Vision-language mixture-of-experts (MoE) models such as Qwen3-VL need balanced loads for fast parallel serving. Standard training pools image and text tokens into one auxiliary loss, assuming training balance holds at inference. Yet we find a surprising mismatch: on a fixed router, balance shifts sharply whenever resolution, dynamic tiling, or image count changes the image-to-text token ratio. Splitting load by modality reveals cross-modal load cancellation: opposing image and text errors cancel near the training ratio, hiding strong skew until the mix changes. To quantify this shift, we derive an exact quadratic law: under fixed modality profiles, one reference run predicts the full response curve, and the image-text gap governs sensitivity. Meanwhile, patches within an image route similarly while patch counts vary, letting large images dominate flat pooling. We propose ReBA (Relax Within, Balance Across) to separate modality losses by token fraction and weight images equally, letting each image specialize while keeping overall visual load even. Across four split backbones, ReBA turns fragile single-ratio balance into stable balance across resolutions, tilings, and image counts without hurting accuracy. Large modality gaps in released native MoEs also show its promise for native post-training. Code is available at https://github.com/ZiangWu-77/ReBA.
