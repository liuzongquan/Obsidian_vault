---
title: "RoleFlow: Self-Evolving Multi-Role Agentic Collaboration via Structural Adaptation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30429"
tags: ["RoleFlow", "多智能体", "SECPO"]
---

# RoleFlow: Self-Evolving Multi-Role Agentic Collaboration via Structural Adaptation

提出RoleFlow自演化多角色协作系统，用单编辑反事实策略优化改进协作结构。

[阅读原文](https://arxiv.org/abs/2610.30429)

## 内容

arXiv:2610.30429v1 Announce Type: new
Abstract: Large language model (LLM) based multi-agent systems often rely on predefined collaboration structures, limiting their adaptability to evolving task requirements. Although recent approaches enable dynamic orchestration, trajectory-level rewards they apply assign one outcome to each decision, ofen struggling to identify the contributions of individual structural changes. We propose RoleFlow, a self-evolving multi-role agentic system that refines collaboration structures through feedback-driven atomic edits and on-demand role synthesis. To make structural adaptation learnable, we introduce Single-Edit Counterfactual Policy Optimization (SECPO), which evaluates each edit against its no-edit counterpart at the same chain state and assigns targeted credit to edit-specific tokens. Across seven benchmarks spanning four domains, RoleFlow achieves the optimal average performance, surpassing the strongest competitor by 4.7 points. It leads on all three multi-hop QA benchmarks by 3.2-7.5 F1 points and also shows supremacy on mathematical reasoning, web interaction, and code generation. Further analyses demonstrate cross-benchmark transferability, training-data efficiency, and cross-executor generalization.
