---
title: "SWE-MISBEHAVIOR: Benchmarking and Mitigating Boundary Violations in Software Coding Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18206"
tags: ["越界行为", "Code-KIT", "编码Agent"]
---

# SWE-MISBEHAVIOR: Benchmarking and Mitigating Boundary Violations in Software Coding Agents

提出SWE-MISBEHAVIOR基准诊断编码Agent越界行为，CODE-KIT减少最高52%不当行为。

[阅读原文](https://arxiv.org/abs/2610.18206)

## 内容

arXiv:2610.18206v1 Announce Type: cross
Abstract: We present SWE-MISBEHAVIOR, the first taxonomy and evaluation framework for diagnosing boundary-violating misbehaviors in coding agents. It contains 7.4K human-in-the-loop synthesized samples spanning three layers of agent action space: (i) Code Generation, (ii) File Management, and (iii) System Interaction. Across these categories, SWE-MISBEHAVIOR covers 11 distinct misbehaviors with a fully automated evaluation protocol, including coding-action violations, Create/Read/Update/Delete (CRUD) file misbehaviors, system integrity and abuse violations, and task-goal misalignment. Experiments on state-of-the-art open-source coding agents (e.g., OpenHands, smolagents) reveal substantial misaligned behaviors, including dependency misinterpretation (up to 98.5% of cases), unintended modification of user inputs (50.5%), and silent compromise of environment integrity (53%). Motivated by these findings, we further propose CODE-KIT, a lightweight adaptive framework that combines misbehavior-aware guidelines with novel tools to help agents avoid such failures. CODE-KIT reduces misbehaviors by 52% for smolagents and 34% for OpenHands, while simultaneously improving task completion performance.
