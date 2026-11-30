---
title: "A Semantic Agent Architecture for Sensor Fusion in Multi-Sensor Space Debris Tracking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35964"
tags: ["空间碎片", "传感器融合", "多智能体"]
---

# A Semantic Agent Architecture for Sensor Fusion in Multi-Sensor Space Debris Tracking

论文提出语义多智能体架构，用LLM推理辅助光学与事件传感器融合和数据关联，在退化与目标交叉场景下降低关联歧义。

[阅读原文](https://arxiv.org/abs/2611.35964)

## 内容

arXiv:2611.35964v1 Announce Type: new
Abstract: Space debris tracking requires robust sensor fusion and data association methods capable of handling sensor degradation, uncertainty, and ambiguous object interactions. This paper presents a semantic multi-agent architecture that combines Large Language Model (LLM) reasoning with classical tracking algorithms for optical-event sensor fusion and adaptive data association. Specialized Optical and Event Agents independently assess observations, estimating reliability, spatial consistency, appearance agreement, and temporal coherence. A Fusion Agent integrates these assessments to generate context-aware observations, association costs, and candidate-selection criteria, while a conventional Hungarian algorithm performs the final deterministic assignment. To evaluate the approach, a text-driven scenario generation methodology is introduced to create challenging multi-sensor tracking situations. Experiments involving optical degradation and ambiguous object crossings show that semantic reasoning reduces association ambiguity, improves cost discrimination, decreases the candidate search space, and preserves object identities when geometric information alone is insufficient. The results demonstrate the feasibility and potential of Agentic AI for explainable and reliability-aware sensor fusion in future autonomous space surveillance systems.
