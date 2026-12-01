---
title: "UniSTEM: A Unified Multimodal Model for Electron-Microscopy Understanding and Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40639"
tags: ["UniSTEM", "电子显微", "多任务"]
---

# UniSTEM: A Unified Multimodal Model for Electron-Microscopy Understanding and Generation

提出UniSTEM统一多模态模型，13项指标中9项超越专用模型，位错检测F1提升6.7%。

[阅读原文](https://arxiv.org/abs/2611.40639)

## 内容

arXiv:2611.40639v1 Announce Type: new
Abstract: In electron microscopy for materials research, general-purpose multimodal models struggle with atomic-scale STEM tasks, while many specialized models address only isolated tasks or narrow workflows. We introduce a six-task benchmark spanning understanding and generation across common STEM materials-analysis needs, including defect detection, crystal-structure and conductivity prediction, differential phase contrast (DPC) field reconstruction, and denoising. Different output objectives can cause interference under joint training, while uneven task performance calls for targeted feedback. To address these challenges, we propose UniSTEM, a unified model built through weak-task identification and feedback, isolated training of understanding and generation modules, and assembly of parallel branches. UniSTEM outperforms task-specific experts on 9 of 13 reported metrics, improving dislocation-detection F1 by 6.7% and reducing conductivity log-MAE by 15.8%. Gains across tasks and imaging conditions suggest that these related capabilities can develop together and support the effectiveness of our multitask training approach for electron microscopy.
