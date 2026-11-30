---
title: "ISA-Bench: A Benchmark for Computational Reasoning Across Instruction Set Architectures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.22878"
tags: ["ISA-Bench", "指令集架构", "代码生成基准"]
---

# ISA-Bench: A Benchmark for Computational Reasoning Across Instruction Set Architectures

提出受限指令集编程游戏基准ISA-Bench并提供完整执行栈，推理模型解出率更高但陌生语法仍是主要失败来源，并提出推理-执行差距分析。

[阅读原文](https://arxiv.org/abs/2609.22878)

## 内容

arXiv:2609.22878v2 Announce Type: replace
Abstract: Large language model code generation benchmarks primarily evaluate well-resourced languages like Python and Java, where models benefit from abundant training data. They provide limited evidence about reasoning in unfamiliar computational models: deriving arithmetic from a single subtract instruction, coordinating parallel programs across communicating nodes, or wiring logic gates into circuits. We present ISA-Bench, a benchmark of programming games with constrained instruction sets. For each game we provide a full execution stack (parser, VM, and verifier), enabling automated evaluation with structured feedback for iterative refinement. Reasoning models achieve higher average solve rates than code-specialized and general-purpose models, but unfamiliar syntax remains a major source of failure. Models solve more tasks with iterative feedback, though the gains vary substantially across architectures. We introduce a reasoning--execution gap (REG) analysis that reveals a recurring disconnect between identifying a plausible computational strategy and expressing it as a correct program in the target ISA. Code is availabe at https://github.com/aditya-pola/ISA-Bench
