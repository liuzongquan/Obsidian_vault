---
title: "RLM: Learning Real-World Automotive Radar Perception through Language Supervision in Simulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.21105"
tags: ["RLM", "雷达感知", "语言监督"]
---

# RLM: Learning Real-World Automotive Radar Perception through Language Supervision in Simulation

在仿真中用车辆数量与空间排布的语言描述预训练雷达表示RLM，在RADIATE上优于CLIP基线的检测AP50。

[阅读原文](https://arxiv.org/abs/2511.21105)

## 内容

arXiv:2511.21105v5 Announce Type: replace
Abstract: Radar supports perception at long range and under adverse weather and low visibility, making it an important sensing modality for autonomous driving. However, radar learning remains fragmented across task-specific architectures and objectives, while limited real-world annotations hinder the development of transferable representations. We present Radar Language Model (RLM), a framework for pretraining radar representations through spatial language supervision in simulation. By describing vehicle counts and their spatial arrangement, language provides a common supervisory signal for tasks with different prediction outputs. We construct over 800,000 radar-caption pairs from 110 hours of diverse simulated driving. We also introduce a new contrastive objective that incorporates spatial scene similarity into radar-language alignment, encouraging representations that capture the structure expressed in these descriptions. The resulting features support scene captioning, vehicle segmentation and bounding-box detection after supervised adaptation to RADIATE dataset. Experiments demonstrate improved count-based F1, IoU, and Dice over vanilla CLIP, alongside the highest mean detection AP50 among the evaluated baselines. Detection gains persist under limited real-world annotation budgets, supporting spatial-language pretraining as a practical route to reusable radar representations.
