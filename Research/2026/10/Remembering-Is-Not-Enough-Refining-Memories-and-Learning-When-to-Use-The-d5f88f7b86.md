---
title: "Remembering Is Not Enough: Refining Memories and Learning When to Use Them in Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36652"
tags: ["DiscernMem", "多智能体记忆", "AutoGen"]
---

# Remembering Is Not Enough: Refining Memories and Learning When to Use Them in Multi-Agent Systems

提出缺陷感知记忆精炼与边界学习元记忆，在AutoGen、CAMEL、MacNet上平均分超最强基线0.51至4.32分。

[阅读原文](https://arxiv.org/abs/2610.36652)

## 内容

arXiv:2610.36652v1 Announce Type: new
Abstract: Memory helps LLM-based multi-agent systems reuse experience, but stored advice can be flawed or applied in the wrong situation. Team-level success or failure alone cannot reliably show whether a memory needs correction or should not have been used. We propose DiscernMem, a training-free framework that improves both memory quality and memory use. To improve quality, Defect-Aware Memory Refinement (DMR) compares team executions with a single memory and with no memory, diagnoses rule defects, and tests repairs on current and earlier tasks to guard against losing previously useful behavior. To guide appropriate use, Boundary-Learning Meta-Memory (BLM) records each memory's past uses and effects, learning when its owner role should apply or avoid it based on task context and incoming messages. Together, these components help teams correct flawed experience while retaining useful rules that were applied incorrectly. Experiments with Qwen3-4B-Instruct-2507 on four benchmarks show that DiscernMem achieves the highest average score on AutoGen, CAMEL, and MacNet, exceeding the strongest reported baselines by 0.51-4.32 points. It leads on code generation and symbolic planning across all three systems, including a PDDL score of 37.71 versus 28.48 on CAMEL.
