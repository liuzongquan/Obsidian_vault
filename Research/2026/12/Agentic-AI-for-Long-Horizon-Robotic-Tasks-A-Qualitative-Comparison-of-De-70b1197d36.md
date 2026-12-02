---
title: "Agentic AI for Long-Horizon Robotic Tasks: A Qualitative Comparison of Design Approaches"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01746"
tags: ["机器人智能体", "长时程任务", "评测协议"]
---

# Agentic AI for Long-Horizon Robotic Tasks: A Qualitative Comparison of Design Approaches

分析21个长时程机器人智能体框架并按五个设计维度分类，指出领域缺乏统一的智能体架构评测协议。

[阅读原文](https://arxiv.org/abs/2612.01746)

## 内容

arXiv:2612.01746v1 Announce Type: cross
Abstract: Large language models (LLMs) have given rise to digital agents that plan, call tools and reflect on their own outputs. A growing number of robot frameworks transfer this pattern to long-horizon physical tasks, using a foundation model that repeatedly decides which skill, tool or subgoal to execute next while lower-level policies or traditional controllers produce the motion. This paper analyses twenty-one such agentic robot frameworks and classifies them along five design dimensions: planning structure, feedback loop, grounding, memory persistence and agent topology. Because the frameworks differ in benchmarks, robots and metrics, we report what each paper's own experiments and ablations show and look for patterns across them. Our main observation is that eight papers compare their framework against a vision-language-action (VLA) model on the same tasks, and most of them report higher success, although the evidence does not show which design choices matter. Two further patterns limit what such results can tell us: eleven frameworks rely on a foundation model to judge whether a step succeeded, but only one reports how accurate this judgement is, and no two frameworks share a benchmark. We conclude that the field lacks a common protocol for evaluating agentic robot systems, because existing benchmarks rank models or policies rather than architectures. We outline one in which compared designs share the executor, the skill library and the foundation model, vary one design dimension at a time, and report the accuracy of their success check and the cost of the loop alongside task success.
