---
title: "PhyCAD: Physics-Aware Text-to-CAD Generation via Hierarchical Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09401"
tags: ["PhyCAD", "Text-to-CAD", "物理约束"]
---

# PhyCAD: Physics-Aware Text-to-CAD Generation via Hierarchical Reinforcement Learning

论文提出物理感知 Text-to-CAD 框架 PhyCAD，用 CAD-CAE 验证器与分层优势 GRPO 训练模型同时满足几何与物理约束。

[阅读原文](https://arxiv.org/abs/2611.09401)

## 内容

arXiv:2611.09401v1 Announce Type: new
Abstract: Language-driven computer-aided design (CAD) generation enables the creation of editable parametric models from text, yet geometric correctness alone does not ensure physical feasibility. We present PhyCAD, a framework for physics-aware Text-to-CAD generation that trains language models to produce executable CadQuery programs under geometric and physical constraints. To support this setting, we construct a Text-to-CAD dataset that links parametric CAD models with geometric specifications, loading conditions, and physical constraints. We further develop an automated CAD--CAE verifier that combines program execution, geometric checks, and finite element analysis to provide feedback for model training. A key learning challenge is to prioritize joint satisfaction of geometric and physical constraints while retaining informative feedback on partial progress. A flat aggregation of heterogeneous rewards can obscure this priority, allowing improvements in individual criteria to compensate for unmet design requirements. We therefore introduce a Hierarchical Balanced Advantage for Group Relative Policy Optimization, grouping candidates into levels according to their verification status and combining between-level progress with objective-wise peer ranking within each level. This formulation preserves cross-level priority in the training signal while providing fine-grained feedback for satisfying constraints and improving feasible designs. Experiments across multiple language models show that PhyCAD consistently improves joint geometric and physical constraint satisfaction. These results demonstrate the value of verifiable engineering feedback for advancing language-driven CAD generation beyond geometric reconstruction toward physics-aware design.
