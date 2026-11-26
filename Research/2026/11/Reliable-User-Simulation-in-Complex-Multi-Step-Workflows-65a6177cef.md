---
title: "Reliable User Simulation in Complex Multi-Step Workflows"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34044"
tags: ["用户模拟器", "ReUST", "多步工作流"]
---

# Reliable User Simulation in Complex Multi-Step Workflows

提出500条HTN工作流基准并发现模拟器保真度随复杂度急剧下降，ReUST提示策略将目标成功率提升超12点。

[阅读原文](https://arxiv.org/abs/2611.34044)

## 内容

arXiv:2611.34044v1 Announce Type: new
Abstract: LLM-based user simulators are increasingly used to evaluate conversational assistants. Yet, these simulators can drift from their assigned goals or fail to exhaustively explore all specified options, causing evaluation errors incorrectly attributed to the assistant. Prior work has examined goal alignment in single-task settings, but many practical scenarios require simulators to execute multi-step workflows with sequential tasks, fallback logic, and cross-task dependencies, where simulator fidelity has not been measured. To close this gap, we introduce a benchmark of 500 workflows represented using the Hierarchical Task Network (HTN) abstraction. Our experiments reveal that the simulator's fidelity degrades sharply with workflow complexity, and that goal drift accounts for the majority of failures. Fidelity also depends on the assistant's response style, with the same simulator scoring substantially better or worse across styles. To address this, we propose ReUST (Reasoning + User State Tracking), a simple prompting strategy to maintain state information across dialogue turns. ReUST improves goal success rate by more than 12 points for mid-sized and large models, and reduces simulator sensitivity to the assistant's response style.
