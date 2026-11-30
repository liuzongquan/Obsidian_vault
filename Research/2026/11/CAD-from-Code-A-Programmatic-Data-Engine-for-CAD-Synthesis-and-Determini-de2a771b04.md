---
title: "CAD-from-Code: A Programmatic Data Engine for CAD Synthesis and Deterministic Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37262"
tags: ["CAD-from-Code", "B-Rep", "数据引擎"]
---

# CAD-from-Code: A Programmatic Data Engine for CAD Synthesis and Deterministic Evaluation

提出程序化数据引擎CAD-from-Code，由共享可执行配方生成B-Rep零件、工程图与装配并配套确定性离线评测，六个LLM智能体得分0.293-0.727。

[阅读原文](https://arxiv.org/abs/2611.37262)

## 内容

arXiv:2611.37262v1 Announce Type: new
Abstract: High-quality data for 3D computer-aided design (CAD) are difficult to scale because geometry, engineering drawings, annotations, and assembly semantics are often created separately. We introduce CAD-from-Code, a programmatic data engine that compiles shared executable recipes and random seeds into validated boundary-representation (B-Rep) parts, dimensioned drawings, structured annotations, and multi-part assemblies. This shared generative specification defines ground truth, controls geometric complexity and diversity, and enables deterministic replay and provenance tracing. Stage-wise validation checks verify geometric validity, task consistency, and assembly constraints. The framework rapidly generates feature-rich cases with higher average geometric complexity than the expert reference sample, without per-case expert design or LLM-generated reference answers. We construct benchmark covering 3D CAD reconstruction, annotation recovery, and assembly, with a deterministic offline evaluator requiring no LLM judges. Six LLM-based agents achieve overall scores of 0.293-0.727, revealing differences in model capabilities. On reconstruction tasks, synthetic and expert-designed cases yield similar overall mean scores and model performance trends. These results support low-cost, reproducible generation of CAD evaluation tasks with verifiable ground truth.
