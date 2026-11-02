---
title: "EvoMemBench: Benchmarking Agent Memory from a Self-Evolving Perspective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.18421"
tags: ["EvoMemBench", "智能体记忆", "自演化"]
---

# EvoMemBench: Benchmarking Agent Memory from a Self-Evolving Perspective

提出EvoMemBench，从自演化视角按记忆范围与内容两轴评测智能体记忆，比较15种方法，长上下文基线仍具竞争力。

[阅读原文](https://arxiv.org/abs/2605.18421)

## 内容

arXiv:2605.18421v3 Announce Type: replace-cross
Abstract: Recent benchmarks for Large Language Model (LLM) agents mainly evaluate reasoning, planning, and execution. However, memory is also essential for agents, as it enables them to store, update, and retrieve information over time. This ability remains under-evaluated, largely because existing benchmarks do not provide a systematic way to assess memory mechanisms. In this paper, we study agent memory from a self-evolving perspective and introduce EvoMemBench, a unified benchmark organized along two axes: memory scope (in-episode vs. cross-episode) and memory content (knowledge-oriented vs. execution-oriented). We compare 15 representative memory methods with strong long-context baselines under a standardized protocol. Results show that current memory systems are still far from a general solution: long-context baselines remain highly competitive, memory helps most when the current context is insufficient or tasks are difficult, and no single memory form works consistently across all settings. Retrieval-based methods remain strong for knowledge-intensive settings, whereas procedural and long-term memory methods are more effective for execution-oriented tasks when their stored experience matches the task structure. We hope EvoMemBench facilitates future research on more effective memory systems for LLM-based agents. Our dataset and code are available at https://github.com/DSAIL-Memory/EvoMemBench.
