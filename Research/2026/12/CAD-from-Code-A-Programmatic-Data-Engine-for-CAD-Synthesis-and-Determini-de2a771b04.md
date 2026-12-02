---
title: "CAD-from-Code: A Programmatic Data Engine for CAD Synthesis and Deterministic Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37262"
tags: ["CAD合成", "B-Rep", "数据引擎"]
---

# CAD-from-Code: A Programmatic Data Engine for CAD Synthesis and Deterministic Evaluation

CAD-from-Code将共享可执行配方编译为B-Rep零件、图纸与装配，用于可复现CAD评测。

[阅读原文](https://arxiv.org/abs/2611.37262)

## 内容

arXiv:2611.37262v2 Announce Type: replace
Abstract: High-quality data for 3D computer-aided design (CAD) are difficult to scale because geometry, engineering drawings, annotations, and assembly semantics are often created separately. We introduce CAD-from-Code, a programmatic data engine that compiles shared executable recipes and random seeds into validated boundary-representation (B-Rep) parts, dimensioned drawings, structured annotations, and multi-part assemblies. This shared generative specification defines ground truth, controls geometric complexity and diversity, and enables deterministic replay and provenance tracing. Stage-wise validation checks verify geometric validity, task consistency, and assembly constraints. The framework rapidly generates feature-rich cases with higher average geometric complexity than the expert reference sample, without per-case expert design or LLM-generated reference answers. We construct benchmark covering 3D CAD reconstruction, annotation recovery, and assembly, with a deterministic offline evaluator requiring no LLM judges. Six LLM-based agents achieve overall scores of 0.293-0.727, revealing differences in model capabilities. On reconstruction tasks, synthetic and expert-designed cases yield similar overall mean scores and model performance trends. These results support low-cost, reproducible generation of CAD evaluation tasks with verifiable ground truth.
