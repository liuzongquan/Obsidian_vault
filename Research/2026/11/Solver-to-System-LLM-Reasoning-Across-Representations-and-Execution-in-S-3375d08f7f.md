---
title: "Solver to System: LLM Reasoning Across Representations and Execution in Scientific Simulation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21964"
tags: ["Solver2System", "PDE求解", "科学推理"]
---

# Solver to System: LLM Reasoning Across Representations and Execution in Scientific Simulation

构建Solver2System数据集评估LLM跨表示一致性并识别物理无效的PDE求解代码，八个开源模型存在表示偏好。

[阅读原文](https://arxiv.org/abs/2611.21964)

## 内容

arXiv:2611.21964v1 Announce Type: cross
Abstract: Simulators based on partial differential equations (PDEs) are widely used to model physical systems, but generating and interpreting PDE solver code with large language models (LLMs) remains challenging. Scientific simulation code is a useful testbed for LLM scientific reasoning because (1) one system can be represented by code, equations, natural language, and numerical trajectories and (2) code can execute successfully while implementing invalid physics. We introduce Solver2System, a dataset of PDE solvers with multiple representations, controlled corruptions, and lexical perturbations, to evaluate whether LLMs can recover the underlying physical system through (1) cross-representation consistency and (2) static and agentic detection of physical invalidity. Across eight open-weight models, LLMs systematically favor some representations when evidence conflicts, and lexical perturbations to code alter interpretation of other unchanged representations. Execution improves physical-validity judgments, but weaker agents can judge correctly without identifying the causal defect. Thus, LLMs may reach correct judgments despite inconsistent representation reconciliation or causal misdiagnosis.
