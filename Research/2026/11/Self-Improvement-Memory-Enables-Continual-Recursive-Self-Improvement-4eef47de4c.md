---
title: "Self-Improvement Memory Enables Continual Recursive Self-Improvement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18856"
tags: ["自改进记忆", "harness优化", "持续进化"]
---

# Self-Improvement Memory Enables Continual Recursive Self-Improvement

提出自改进记忆SIM，为harness优化器记录编辑理由与结果，跨数据集与跨模型延续时提升最终得分，编码域平均+2.36分。

[阅读原文](https://arxiv.org/abs/2611.18856)

## 内容

arXiv:2611.18856v1 Announce Type: cross
Abstract: Harness optimization is often studied with a fixed policy model and benchmark. When either changes, the optimizer must decide which parts of an evolved harness to reuse or revise, but the harness alone may not explain why earlier edits were made or how they performed. In this work, we study Continual Recursive Self-Improvement (CRSI), a setting for continuing existing harness-optimization methods across compatible benchmarks or policy models. We propose Self-Improvement Memory (SIM) for the harness optimizer, rather than the task-solving policy. SIM groups edits by recurring harness problem and records their rationale, predicted and observed outcomes, and evaluation context. New attempts extend this history as optimization continues. In our experiments across four domains, SIM achieves higher final scores than harness-only and root-cause-only continuation in cross-dataset and pairwise cross-model comparisons. Across ten independent source runs in coding, paired continuations with SIM improve final scores by an average of 2.36 points over harness-only continuation ($p=0.003$).
