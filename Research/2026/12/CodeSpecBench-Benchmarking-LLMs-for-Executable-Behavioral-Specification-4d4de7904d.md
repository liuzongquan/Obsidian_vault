---
title: "CodeSpecBench: Benchmarking LLMs for Executable Behavioral Specification Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.12268"
tags: ["CodeSpecBench", "行为规约", "仓库级任务"]
---

# CodeSpecBench: Benchmarking LLMs for Executable Behavioral Specification Generation

发布CodeSpecBench，用可执行前后条件评测LLM生成行为规约，最优模型仓库级任务通过率仅20.2%。

[阅读原文](https://arxiv.org/abs/2604.12268)

## 内容

arXiv:2604.12268v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) can generate code from natural language, but the extent to which they capture intended program behavior remains unclear. Executable behavioral specifications, defined via preconditions and postconditions, provide a concrete means to assess such understanding. However, existing work on specification generation is limited in evaluation methodology, task settings, and specification expressiveness. We introduce CodeSpecBench, a benchmark for executable behavioral specification generation under an execution-based evaluation protocol. CodeSpecBench supports both function-level and repository-level tasks and encodes specifications as executable Python functions. Constructed from diverse real-world codebases, it enables a realistic assessment of both correctness, by accepting valid behaviors, and completeness, by rejecting invalid behaviors. Evaluating 15 state-of-the-art LLMs on CodeSpecBench, we observe a sharp performance degradation on repository-level tasks, where the best model attains only a 20.2% pass rate. We further find that specification generation is substantially more challenging than code generation, indicating that strong coding performance does not necessarily reflect deep understanding of intended program semantics. Our data and code are available at https://github.com/SparksofAGI/CodeSpecBench.
