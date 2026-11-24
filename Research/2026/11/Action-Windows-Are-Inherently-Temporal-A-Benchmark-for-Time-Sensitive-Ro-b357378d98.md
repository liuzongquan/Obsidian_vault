---
title: "Action Windows Are Inherently Temporal: A Benchmark for Time-Sensitive Robotic Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29558"
tags: ["AWAIT", "时间敏感", "操作基准"]
---

# Action Windows Are Inherently Temporal: A Benchmark for Time-Sensitive Robotic Manipulation

提出AWAIT仿真基准，在计入决策与执行耗时的前提下评估VLM智能体在有限时间窗口内完成任务的能力。

[阅读原文](https://arxiv.org/abs/2611.29558)

## 内容

arXiv:2611.29558v1 Announce Type: cross
Abstract: Vision-language model (VLM) agents have surpassed learned-policy baselines on existing robotic manipulation benchmarks. However, these agents still struggle with time-sensitive everyday tasks that existing benchmarks for VLM agents cover only partially. In these tasks, evolving physical processes create finite windows for successful intervention. These action windows are inherently temporal and impose a shared time budget on decision making and physical execution. Coordinating intervention within this budget requires agents to determine when the window opens. We introduce AWAIT, a simulation benchmark that evaluates task completion within action windows while accounting for decision and execution time. Our evaluation reveals difficulties in recognizing window onset and shows that successive decisions and movements can exhaust an action window even when each decision takes less than the window duration. Project page: https://eyja42.github.io/await-site/.
