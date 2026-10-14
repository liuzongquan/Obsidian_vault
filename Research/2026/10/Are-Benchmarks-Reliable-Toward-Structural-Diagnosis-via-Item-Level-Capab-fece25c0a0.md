---
title: "Are Benchmarks Reliable? Toward Structural Diagnosis via Item-Level Capability Boundaries"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.33196"
tags: ["BSDProbe", "基准诊断", "条目级"]
---

# Are Benchmarks Reliable? Toward Structural Diagnosis via Item-Level Capability Boundaries

提出条目级基准结构诊断框架BSDProbe，在六个基准上识别潜在异常条目并提升区分度17.9%。

[阅读原文](https://arxiv.org/abs/2609.33196)

## 内容

arXiv:2609.33196v2 Announce Type: replace
Abstract: Evaluating large language models (LLMs) relies heavily on benchmark scores, yet aggregate metrics can obscure whether individual items serve their intended measurement purpose. BSDProbe provides an item-level framework for benchmark structural diagnosis that jointly characterizes correctness transitions and their supporting response evidence. Repeated responses along an empirically ordered model axis yield complementary correctness and normalized entropy trajectories, from which four-dimensional profiles of boundary position, boundary width, boundary-signal validity, and order consistency are constructed for benchmark-level aggregation. Experiments on six benchmarks identify varying proportions of potentially anomalous items. With Qwen3 as both the selection and reference axis, BSDProbe achieves a 17.9\% mean relative improvement in normalized discrimination ratio over the best baseline per benchmark and matches or exceeds all baselines in ranking agreement with the full benchmark.
