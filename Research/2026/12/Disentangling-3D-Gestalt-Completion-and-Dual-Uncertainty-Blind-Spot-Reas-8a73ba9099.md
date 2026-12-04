---
title: "Disentangling 3D Gestalt Completion and Dual-Uncertainty Blind-Spot Reasoning in Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05038"
tags: ["3D完形", "遮挡不确定性", "SemanticKITTI"]
---

# Disentangling 3D Gestalt Completion and Dual-Uncertainty Blind-Spot Reasoning in Autonomous Driving

基于4649个SemanticKITTI关键帧构建遮挡推理QA基准，提出双头QG-3DGC使ENV AUROC达72.05%。

[阅读原文](https://arxiv.org/abs/2612.05038)

## 内容

arXiv:2612.05038v1 Announce Type: new
Abstract: Autonomous-driving vision-language models (VLMs) increasingly answer 3D spatial queries, yet existing benchmarks equate absent surface returns with empty space and conflate geometric occlusion, occluded-zone occupancy risk, and model predictive uncertainty. Across 4,649 SemanticKITTI SSC keyframes, we audit 36,134 diagnostic QA pairs and build OccReason-KITTI-Clean (21,049 train / 4,716 Val 08) with single-scan visible anchors, chance-level text/letter probes, and 1:1 matched-occluded-zone occupancy tests (ENV), where 10-feature geometric rules reach 54.68% AUROC. We propose Dual-Head QG-3DGC, uniting 3D frustum completion, paraxial Beer-Lambert attenuation, Metric 3D RoI context-halo pooling, stop-gradient heads, and a 36-token Qwen2.5-VL-7B LoRA bridge. On Val 08, RGB-Only LoRA leads All-6, whereas pure-3D QG-3DGC reaches 72.05% ENV AUROC (75.00% 1:1 bipartite matching, 4.6\* lower ECE), cuts horizon MAE to 2.66 m (+17.06%), and cuts AURC to 30.50%, while 36-token LoRA attains 57.55% All-6, 68.83% ENV AUROC, and 27.23% AURC.
