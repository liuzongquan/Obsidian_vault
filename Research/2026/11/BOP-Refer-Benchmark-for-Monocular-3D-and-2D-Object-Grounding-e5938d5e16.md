---
title: "BOP-Refer: Benchmark for Monocular 3D and 2D Object Grounding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34862"
tags: ["BOP-Refer", "单目3D定位", "VLM评测"]
---

# BOP-Refer: Benchmark for Monocular 3D and 2D Object Grounding

发布BOP-Refer基准评测17个前沿VLM单目定位，最佳2D AP 72.6%、3D仅12.4%。

[阅读原文](https://arxiv.org/abs/2611.34862)

## 内容

arXiv:2611.34862v1 Announce Type: cross
Abstract: We introduce BOP-Refer, the first benchmark for monocular 3D and 2D grounding of everyday and industrial objects sourced from 9 diverse BOP datasets. We pair images from these datasets with VLM-generated and human-verified referring expressions, and derive accurate ground-truth 3D and 2D bounding boxes of the referred objects from their 3D models and 6DoF pose annotations. Our systematic evaluation of 17 frontier VLMs across the major proprietary and open-weight families (Gemini, GPT, Claude, Qwen, Gemma) shows that the best model, Gemini 4 Carbon, reaches 72.6% AP\_IoU2D in 2D but only 12.4% AP\_IoU3D in 3D, despite the more lenient IoU thresholds in 3D. The predicted 3D boxes are usually centered on the target objects in the image but often off in depth by more than the object's size, suggesting that metric scale estimation, which needs reliable object size priors, is currently by far the main source of error.
