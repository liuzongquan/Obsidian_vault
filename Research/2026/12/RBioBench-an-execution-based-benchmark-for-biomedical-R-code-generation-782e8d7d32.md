---
title: "RBioBench: an execution-based benchmark for biomedical R code generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02482"
tags: ["RBioBench", "R代码生成", "生物医学"]
---

# RBioBench: an execution-based benchmark for biomedical R code generation

提出RBioBench基准含296项Bioconductor任务，最佳模型直通率55.4%，执行反馈后达82.4%。

[阅读原文](https://arxiv.org/abs/2612.02482)

## 内容

arXiv:2612.02482v1 Announce Type: cross
Abstract: Language models and coding agents increasingly generate R code for biomedical analyses, but reliable results require more than code that runs. Existing benchmarks rarely compare outputs with reference results or distinguish execution failures from silent errors that produce plausible but incorrect results. We introduce RBioBench, a benchmark of 296 Bioconductor and Pharmaverse tasks with hidden reference outputs and diagnostic tools that separate interface errors, which prevent code from running, from silent errors. Evaluated directly across all tasks, the best-performing model passes 55.4%; most clinical-task crashes stem from nonexistent functions or arguments. Agents that execute and revise code achieve pass rates of up to 82.4%, primarily by correcting interface errors, yet 25% of their error-free runs still generate incorrect outputs. These findings suggest that execution feedback helps agents learn how to use scientific software more than what analyses to perform. RBioBench offers a benchmark and a verifier for self-correcting scientific agents.
