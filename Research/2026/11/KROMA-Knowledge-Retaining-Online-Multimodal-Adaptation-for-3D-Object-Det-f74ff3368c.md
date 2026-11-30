---
title: "KROMA: Knowledge-Retaining Online Multimodal Adaptation for 3D Object Detection in Changing Driving Conditions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37227"
tags: ["KROMA", "3D检测", "在线自适应"]
---

# KROMA: Knowledge-Retaining Online Multimodal Adaptation for 3D Object Detection in Changing Driving Conditions

提出KROMA监督在线自适应框架，复用并保留历史知识，用于变化驾驶条件下的多模态3D检测。

[阅读原文](https://arxiv.org/abs/2611.37227)

## 内容

arXiv:2611.37227v1 Announce Type: new
Abstract: Autonomous driving requires reliable multimodal 3D object detection under changing environmental conditions. Although online adaptation enables detectors to learn from incoming observations, existing methods struggle to identify and reuse relevant historical knowledge while preserving previously acquired capabilities and retaining useful adaptations. We propose KROMA, a supervised online adaptation framework integrating context-aware knowledge reuse with knowledge-preserving learning. KROMA organizes detector states according to compositional semantic attributes, enabling relevant historical knowledge to be retrieved and reused as conditions evolve. It reactivates retained states for recurring contexts, while selecting suitable historical states for new contexts based on current detection performance. Context-specific residual adaptation and knowledge-preserving mechanisms mitigate knowledge interference, while selective state retention preserves useful updates for future reuse. Extensive experiments demonstrate that KROMA achieves $AP\_{3D}^{0.3}$ of 73.55%, outperforming the strongest baselines by 7.7 percentage points, while achieving a favorable accuracy-efficiency trade-off. Further analysis demonstrates its advantages under challenging driving conditions, including heavy snow, foggy mountain roads, and nighttime driving. Our code will be made publicly available.
