---
title: "LoopWeaver: Weaving Feedback Loops into Hierarchical Generation under Constraints"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.04996"
tags: ["LoopWeaver", "长文本生成", "DPO"]
---

# LoopWeaver: Weaving Feedback Loops into Hierarchical Generation under Constraints

论文提出两阶段偏好优化的分层长文本生成流程LoopWeaver，在四个结构化场景提升约束准确率与文本质量。

[阅读原文](https://arxiv.org/abs/2603.04996)

## 内容

arXiv:2603.04996v3 Announce Type: replace
Abstract: Large Language Models face a multi-objective optimization problem in constrained long-text generation, balancing global structure, local coherence, and constraint satisfaction. We propose LoopWeaver, a hierarchical workflow with two sequential offline preference-optimization stages. Constraint-aware planning produces structured plans, feasibility filtering removes invalid plans, and a shared deterministic reward constructs preference pairs for plan-level and generation-level DPO. At inference time, LoopWeaver remains feed-forward: it generates and revises a complete plan, filters the revised plan, and then generates segments conditioned on the current sub-plan and running narrative. We evaluate the method on four LongGenBench-style structured scenarios across multiple backbones. Results show improvements in both constraint accuracy and text quality across all four open-source backbones. Our software and data are publicly available at https://github.com/cgtaa-cmyk/LoopWeaver.
