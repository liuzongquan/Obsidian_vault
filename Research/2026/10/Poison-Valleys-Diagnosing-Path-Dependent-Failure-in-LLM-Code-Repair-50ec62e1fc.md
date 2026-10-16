---
title: "Poison Valleys: Diagnosing Path-Dependent Failure in LLM Code Repair"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21514"
tags: ["Poison Valleys", "代码修复", "错误假设"]
---

# Poison Valleys: Diagnosing Path-Dependent Failure in LLM Code Repair

论文追踪代码修复的路径依赖失败，错误机制从假设移到计划使失败率增28.9–32.2%。

[阅读原文](https://arxiv.org/abs/2610.21514)

## 内容

arXiv:2610.21514v1 Announce Type: cross
Abstract: When code-repair agents fail, final tests reveal that a patch is wrong but not which earlier commitment caused it or which software obligation failed. Poison Valleys traces this path in 1,844 model requests on two synthetic Python cases: PersistQueue adds atomic batch claiming to a disk-backed queue, while Dijkstra adds source-sensitive filtering to shortest-path search. We define plausible but incorrect software mechanisms, place each in a model's hypothesis, implementation plan, or both, and evaluate the generated code with an Oracle and targeted diagnostic coordinates. Moving the misconception from hypothesis to plan increased failure by 32.2% in PersistQueue and 28.9% in Dijkstra after matching the experimental mix. Different misconceptions produced distinct, model-dependent patterns of violated obligations, although several could converge on the same behavior. This creates a measured connection from upstream misconception to code mechanism and failure form. Code, data, and demo: https://poisonvalleys.org.
