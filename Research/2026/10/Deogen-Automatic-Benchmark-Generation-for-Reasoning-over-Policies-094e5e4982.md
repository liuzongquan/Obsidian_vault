---
title: "Deogen: Automatic Benchmark Generation for Reasoning over Policies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38687"
tags: ["DeoGen", "道义推理", "基准生成"]
---

# Deogen: Automatic Benchmark Generation for Reasoning over Policies

DeoGen将政策规则自动形式化为一阶逻辑并生成决策树基准，发现前沿模型在信息不足时仍常强行给出裁决。

[阅读原文](https://arxiv.org/abs/2610.38687)

## 内容

arXiv:2610.38687v1 Announce Type: new
Abstract: Language models are increasingly being deployed in regulated settings, where a model must apply given rules to the facts of a situation to determine a verdict. Benchmarking this capability, known as deontic reasoning, remains a costly and manual process, with existing datasets largely hand-crafted. In this paper, we present DeoGen, a scalable, automatic, and parametrizable benchmark generator for deontic reasoning. By autoformalizing policy rules to first-order logic, we can construct decision trees that capture possible outcome trajectories. Each path down a tree becomes a benchmark entry, with each tree producing combinatorially many entries relative to tree depth. Paths ending at a leaf entail a verdict, while non-leaf paths measure a model's ability to abstain when presented with insufficient information. Evaluations show frontier models return the correct verdict 89-92% of the time. Notably, performance degrades (22-40% correct) on entries without sufficient information to claim a verdict, even with explicit instructions to abstain in such cases. In all, DeoGen presents an automatic, scalable, and parametric method for generating deontic reasoning benchmarks.
