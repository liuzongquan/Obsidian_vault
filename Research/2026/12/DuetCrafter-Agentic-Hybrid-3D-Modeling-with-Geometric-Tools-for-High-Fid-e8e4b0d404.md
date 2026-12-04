---
title: "DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06105"
tags: ["DuetCrafter", "Agentic 3D建模", "网格生成"]
---

# DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation

提出混合式agentic 3D建模框架，将原生3D生成与程序化建模结合，并用接触对齐与ARAP变形工具处理部件装配，几何质量与图像对齐优于3D代码agent。

[阅读原文](https://arxiv.org/abs/2612.06105)

## 内容

arXiv:2612.06105v1 Announce Type: new
Abstract: Agentic coding has made 3D modeling increasingly interactive, yet existing modeling agents rely primarily on procedural scripts and struggle to represent intricate free-form geometry. We present \method, a hybrid agentic 3D modeling framework that integrates native 3D generation as a first-class primitive alongside procedural modeling, linking high-level visual reasoning with geometry-aware manipulation through three components. First, a whole-to-part visual planner uses whole-object multi-view images as shared context to guide multi-view part completion. The resulting part images condition native 3D generation, promoting spatial and geometric consistency across independently generated 3D components. Second, agent-accessible geometric tools operate directly on generated meshes: contact-region alignment estimates rigid placement from rendered surface correspondences, while as-rigid-as-possible (ARAP) deformation resolves residual interpenetrations and surface mismatches. Third, an agentic orchestrator coordinates hybrid part selection, typed assembly relations, and rendered feedback, supported by dependency-aware execution and a four-step distilled native generator to curb per-part inference cost. Across a diverse benchmark, \method outperforms both 3D-code agents and recent part-level generation models in geometric quality, aesthetics, and alignment with the input image.
