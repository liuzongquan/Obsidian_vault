---
title: "MAC-Bench: Benchmarking Multi-Agent Collaboration via Interconnected Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01728"
tags: ["MAC-Bench", "多智能体", "任务依赖"]
---

# MAC-Bench: Benchmarking Multi-Agent Collaboration via Interconnected Tasks

发布MAC-Bench，通过互联任务和共享资源约束评测LLM多智能体协作，而非预设角色协议。

[阅读原文](https://arxiv.org/abs/2611.01728)

## 内容

arXiv:2611.01728v2 Announce Type: replace-cross
Abstract: Large language model (LLM)-based multi-agent systems (MAS) tackle challenging tasks by dividing work among agents and coordinating their contributions toward shared objectives. Evaluating these systems therefore requires benchmarks that assess not only task-solving performance but also the ability to handle interdependent work. However, existing benchmarks often emphasize task difficulty without substantial collaboration requirements or evaluate only a limited range of predefined collaboration patterns. In this paper, we introduce MAC-Bench, a comprehensive benchmark for evaluating multi-agent collaboration through interconnected tasks. Rather than imposing predefined agent roles or communication protocols, MAC-Bench embeds collaboration requirements directly into task dependencies and shared-resource constraints. Specifically, we mine reusable collaboration structures from selected benchmark tasks at two levels. Local collaboration patterns capture recurring interactions among subtasks, while global task structures characterize how these interactions contribute to complete workflows. Through coarse-to-fine composition, these structures are recombined into task graphs combining different collaboration requirements. Tasks are instantiated in executable environments with automated verification of partial progress and complete task resolution.
