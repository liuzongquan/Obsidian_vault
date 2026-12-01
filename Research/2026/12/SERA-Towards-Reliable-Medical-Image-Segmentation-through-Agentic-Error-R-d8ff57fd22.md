---
title: "SERA: Towards Reliable Medical Image Segmentation through Agentic Error Review"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38016"
tags: ["SERA", "医学分割", "智能体审查"]
---

# SERA: Towards Reliable Medical Image Segmentation through Agentic Error Review

提出SERA智能体框架，分阶段筛查、器官特异分析与证据验证3D器官分割错误并输出定位与依据。

[阅读原文](https://arxiv.org/abs/2611.38016)

## 内容

arXiv:2611.38016v1 Announce Type: cross
Abstract: Deep learning has been widely adopted for organ segmentation in medical images, yet its predictions can still contain errors, such as missing target tissue or incorrectly including surrounding structures. Experts typically identify these errors by examining tissue contrast, anatomical continuity, and organ-specific characteristics across multiple views. However, manual review is time-consuming, and existing automated methods often require experts to interpret the detected errors. We propose SERA, an agentic framework for detecting and localizing errors in 3D organ segmentations. SERA follows a structured review process that combines rapid screening, organ-specific analysis, and evidence-based verification. First, a lightweight logistic regression model scores slices using features inspired by expert review, including boundary contrast, mask area changes, and inter-slice overlap; the agent sets a threshold to select slices for inspection. For each selected slice, SERA generates initial bounding boxes based on organ-specific intensity and geometric features. The agent then examines windowed images, multiplanar views, and tissue measurements, using organ profiles to distinguish segmentation errors from normal anatomical structures. It further refines the bounding boxes through additional observations and geometric tools to improve localization accuracy. Finally, a verification step resolves ambiguous cases and reduces incorrect predictions. SERA outputs the location, type, confidence, and supporting evidence for each detected error. We evaluate SERA across multiple organs and CT and MRI datasets, demonstrating its effectiveness in detecting and localizing segmentation errors.
