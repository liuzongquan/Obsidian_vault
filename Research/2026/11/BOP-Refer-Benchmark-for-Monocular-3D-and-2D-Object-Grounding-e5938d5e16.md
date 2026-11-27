---
title: "BOP-Refer: Benchmark for Monocular 3D and 2D Object Grounding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34862"
tags: ["BOP-Refer", "单目3D定位", "Gemini 4 Carbon"]
---

# BOP-Refer: Benchmark for Monocular 3D and 2D Object Grounding

发布覆盖9个BOP数据集的单目2D/3D指代定位基准，评测17个VLM，最好模型2D达72.6% AP而3D仅12.4%。

[阅读原文](https://arxiv.org/abs/2611.34862)

## 内容

arXiv:2611.34862v1 Announce Type: cross
Abstract: We introduce BOP-Refer, the first benchmark for monocular 3D and 2D grounding of everyday and industrial objects sourced from 9 diverse BOP datasets. We pair images from these datasets with VLM-generated and human-verified referring expressions, and derive accurate ground-truth 3D and 2D bounding boxes of the referred objects from their 3D models and 6DoF pose annotations. Our systematic evaluation of 17 frontier VLMs across the major proprietary and open-weight families (Gemini, GPT, Claude, Qwen, Gemma) shows that the best model, Gemini 4 Carbon, reaches 72.6% AP\_IoU2D in 2D but only 12.4% AP\_IoU3D in 3D, despite the more lenient IoU thresholds in 3D. The predicted 3D boxes are usually centered on the target objects in the image but often off in depth by more than the object's size, suggesting that metric scale estimation, which needs reliable object size priors, is currently by far the main source of error.
