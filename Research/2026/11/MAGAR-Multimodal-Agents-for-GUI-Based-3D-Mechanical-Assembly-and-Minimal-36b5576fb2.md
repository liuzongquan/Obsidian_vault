---
title: "MAGAR: Multimodal Agents for GUI-Based 3D Mechanical Assembly and Minimal Rework"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02472"
tags: ["MAGAR", "GUI代理", "3D装配"]
---

# MAGAR: Multimodal Agents for GUI-Based 3D Mechanical Assembly and Minimal Rework

发布4000样本GUI 3D机械装配基准MAGAR-Bench，并提出选择性纠正框架MAGAR。

[阅读原文](https://arxiv.org/abs/2611.02472)

## 内容

arXiv:2611.02472v2 Announce Type: replace
Abstract: A GUI command can be correct at the interface level yet still produce an incorrect assembly. An agent must identify the relevant components, respect their structural relationships, and determine which parts should move during recovery. We introduce MAGAR-Bench, a benchmark of 4,000 multimodal samples from 26 assembly families that separates Assembly Decision, Atomic Action, and Minimal Rework. For rework, the objective counts distinct moved parts within the validated recovery candidate set for each state, rather than the number of actions. We also introduce MAGAR, a selective correction framework built on a frozen policy obtained by supervised fine-tuning. Its key design matches correction granularity to output dependencies. Structured candidates revise assembly fields and rework scope, while complete action candidates keep native GUI primitives coupled with their parameters. A learned selector retains the original prediction unless a candidate passes a task-specific intervention threshold. On recorded states from held-out assembly families, MAGAR improves Overall, the task-balanced aggregate, from 37.50 to 41.39, with gains on all three tasks. Across 209 interventions, 70 correct an error and 22 introduce one. These results support task-specific correction while highlighting the remaining tradeoff between fixing errors and preserving reliable predictions.
