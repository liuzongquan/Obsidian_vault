---
title: "CodeWalk: Generating Coding Benchmarks by Walking a Problem Graph"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15345"
tags: ["CodeWalk", "代码基准生成", "问题图"]
---

# CodeWalk: Generating Coding Benchmarks by Walking a Problem Graph

提出通过组合已验证原子问题生成编码基准的CodeWalk，无需模型生成或验证即可构造高难度任务。

[阅读原文](https://arxiv.org/abs/2610.15345)

## 内容

arXiv:2610.15345v1 Announce Type: cross
Abstract: High-quality coding problems are expensive to collect. Benchmarks such as SWE-bench rely on substantial human curation, while synthetic alternatives typically rely on costly model generation and validation. In this work, we show that new coding problems can be created at almost no cost by composing existing ones. We formulate problem generation as code composition: verified atomic problems are combined into level-$N$ tasks, and a task is kept only if every atomic problem remains unsolved and a joint reference solution passes the same check used at evaluation time. The entire task-construction process is programmatic and requires no language-model generation or validation. We instantiate this approach in four coding settings: multi-bug repair, proof completion, complexity analysis, and clone equivalence. The generated tasks are challenging for frontier models, which all degrade as compositional depth increases. The generated tasks are also useful as training data: rejection-sampling fine-tuning on them improves Qwen3.5-9B at every composition level.
