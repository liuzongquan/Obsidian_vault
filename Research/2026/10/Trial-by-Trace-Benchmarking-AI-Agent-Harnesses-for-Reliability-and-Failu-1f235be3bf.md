---
title: "Trial by Trace: Benchmarking AI Agent Harnesses for Reliability and Failure Attribution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32285"
tags: ["harness", "失败归因", "评测基准"]
---

# Trial by Trace: Benchmarking AI Agent Harnesses for Reliability and Failure Attribution

论文提出 TraceTrial-Bench，从七个维度评估 Agent harness 可靠性，3420 次运行中 harness 得分 59.8%-72.0%，31.1% 的运行任务成功但违反至少一项 harness 标准。

[阅读原文](https://arxiv.org/abs/2610.32285)

## 内容

arXiv:2610.32285v1 Announce Type: new
Abstract: LLM agents are increasingly used to solve real-world problems, and their effectiveness depends on both the underlying models and the harnesses that support their operation. However, most existing benchmarks focus on model capabilities and overall agent performance, with limited attention to the evaluation of agent harnesses. To address this gap, we introduce TraceTrial-Bench, which organizes harness reliability into seven components covering context, execution, governance, lifecycle, observability, tools, and verification. We construct 95 expert-level, mechanism-oriented tasks with executable or state-based ground truth to support semantically equivalent comparisons while preserving the native behavior of each harness. We design a Trajectory Tracing (TT) module to capture agent execution traces and introduce a two-layer evaluation framework that separately assesses agent performance and harness reliability. In addition, we design a Multi-source Evidence Acquisition (MEA) module to provide evidence from the agent context, harness, and execution environment for LLM-based evaluation, and develop a Failure Attribution (FA) module that uses explicit mechanism chains to support attribution at the run level. Across 4 harnesses, 9 models, and 95 tasks, our evaluation of 3,420 runs yields macro-averaged harness scores ranging from 59.8% to 72.0%, while 31.1% of runs achieve task success despite failing at least one harness criterion. TraceTrial-Bench provides an auditable and reproducible foundation for comparing agent harnesses, diagnosing their failures, and studying how harness design interacts with model behavior.
