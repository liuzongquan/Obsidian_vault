---
title: "RealEmbedBench: Benchmarking LLMs on Real-World Application-Layer Embedded Software Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11469"
tags: ["RealEmbedBench", "嵌入式软件", "跨OS翻译"]
---

# RealEmbedBench: Benchmarking LLMs on Real-World Application-Layer Embedded Software Tasks

发布5142样本的应用层嵌入式软件基准，覆盖代码生成、状态机建模与跨OS翻译，六模型表现差异显著。

[阅读原文](https://arxiv.org/abs/2611.11469)

## 内容

arXiv:2611.11469v1 Announce Type: new
Abstract: Large language models (LLMs) perform well on general coding tasks, but their capabilities in application-layer embedded software development remain underexplored. Existing embedded benchmarks primarily focus on hardware-in-the-loop validation in simulated environments. We introduce RealEmbedBench, a benchmark of 5,142 samples covering three application-layer tasks: code generation and completion, state machine modeling and implementation, and cross-OS code translation. We evaluate six representative LLMs and find substantial performance differences across tasks and models. Project context, especially the local code window, significantly affects code generation and completion. Models perform reasonably well at state machine modeling but struggle to translate these models into executable code. Cross-OS translation performance varies substantially by direction. Translation from Harmony to RT-Thread is particularly challenging, with an average pass rate of 0.1667. These findings suggest that developers should consider local code context when using LLMs for code generation and completion and select models according to the translation direction. They also motivate the use of more real-world state machine implementation data in LLM training to narrow the gap between modeling and executable code.
