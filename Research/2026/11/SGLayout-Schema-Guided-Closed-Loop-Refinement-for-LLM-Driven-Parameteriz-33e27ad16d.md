---
title: "SGLayout: Schema-Guided Closed-Loop Refinement for LLM-Driven Parameterized Layout Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25410"
tags: ["SGLayout", "参数化版图", "闭环优化"]
---

# SGLayout: Schema-Guided Closed-Loop Refinement for LLM-Driven Parameterized Layout Generation

提出SGLayout模式引导闭环框架，将几何评估违规反投影到代码目标，参数化版图通过率76.79%。

[阅读原文](https://arxiv.org/abs/2611.25410)

## 内容

arXiv:2611.25410v1 Announce Type: cross
Abstract: Large Language Models (LLMs) have shown strong potential in parameterized layout generation via tool-augmented code synthesis. However, LLMs lack spatial awareness, making one-shot generation unreliable. While layout quality can be evaluated with established techniques, a critical gap remains: geometric-domain evaluation outcomes cannot be directly translated into actionable code-level fixes, trapping iterative refinement in blind refactoring. We propose SGLayout, a self-refining framework that closes this gap via a schema-guided mechanism. Upon code execution, a structured schema captures the correspondence between each code-level instance and its geometric attributes, establishing a bidirectional link between code space and geometry space. Emulating engineer review practices, SGLayout evaluates layouts along two complementary dimensions: intent compliance through quantitative structural checking and qualitative vision-language assessment, and rule compliance through DRC. All identified violations are then back-projected through the schema onto precise code targets, enabling surgical repair. This closed-loop process iterates until layout convergence. On a curated benchmark of 112 parameterized layout generation tasks using GDSFactory, SGLayout achieves a 76.79% pass rate, compared with 50.89% for the strongest baseline.
