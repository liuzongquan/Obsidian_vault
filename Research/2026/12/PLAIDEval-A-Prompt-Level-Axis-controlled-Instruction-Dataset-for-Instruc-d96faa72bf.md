---
title: "PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06258"
tags: ["PLAIDEval", "指令遵循", "验证器"]
---

# PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers

构建1450条五切分指令遵循基准，统一78类约束验证器，前沿模型严格通过率仅0.37。

[阅读原文](https://arxiv.org/abs/2612.06258)

## 内容

arXiv:2612.06258v1 Announce Type: new
Abstract: Instruction-following (IF) is a popular task for evaluating Large Language Models (LLMs). IF benchmarks use different constraint vocabularies (e.g. answer in under 100 words) and scorers, making their scores difficult to compare. We analyze 11 IF benchmarks to identify gaps in what they test and instantiate a shared suite of 78 constraint types from the instructions for comparison on a common scale. Reasoning directives and in-context examples are rare, while unsolvable instructions are nearly absent. To address these gaps, we introduce PLAIDEval, a benchmark of 1,450 items in five splits: Base, Reason, ICL, Agentic, and Unsolvable. A synthetic pipeline generates each instruction together with its verifiers and a hardening filter selects the final items. On the 1,300 items outside Unsolvable, the best frontier model scores .37 and the best local model scores .25 STRICT (items passing all verifiers), compared with .70-.95 on existing benchmarks, and models fail most on the gap splits. We release the benchmark and verifiers under the Apache 2.0 license at https://github.com/IBM/PLAIDEval.
