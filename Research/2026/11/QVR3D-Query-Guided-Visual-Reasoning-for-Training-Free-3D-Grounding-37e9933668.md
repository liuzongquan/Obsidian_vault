---
title: "QVR3D: Query-Guided Visual Reasoning for Training-Free 3D Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01084"
tags: ["QVR3D", "免训练3D定位", "ScanRefer"]
---

# QVR3D: Query-Guided Visual Reasoning for Training-Free 3D Grounding

论文提出免训练查询引导3D视觉定位框架QVR3D，在ScanRefer与Nr3D上取得SOTA零样本性能。

[阅读原文](https://arxiv.org/abs/2611.01084)

## 内容

arXiv:2611.01084v1 Announce Type: new
Abstract: 3D visual grounding localizes objects in 3D scenes from natural language descriptions, requiring reasoning over semantics, spatial relationships, and multi-view observations. Training-free approaches avoid costly annotations but often rely on explicit scene transformation or scene-level frame selection, which may waste limited visual capacity on query-irrelevant regions. We observe that effective grounding should prioritize observations that provide evidence for the query rather than uniformly represent the entire scene. Based on this insight, we introduce QVR3D, a query-guided visual reasoning framework that operates on RGB-D observations using off-the-shelf foundation models. QVR3D combines Query-Guided Maximum Coverage (QGMC) for selecting complementary query-relevant views with Grounding Probability Estimation (GPE) that integrates instance confidence, attribute consistency, and relationship consistency. The framework supports both single- and multi-object grounding without task-specific adaptation. Experiments on ScanRefer and Nr3D achieve state-of-the-art zero-shot performance, while QGMC also improves frame efficiency across multiple 3D vision-language tasks. Our code is available at https://github.com/jwliao1209/QVR3D.
