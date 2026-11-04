---
title: "Planning-Coding Separation in LLM-Based Code Generation: An Empirical Study"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04320"
tags: ["规划编码分离", "代码生成", "LLM组合"]
---

# Planning-Coding Separation in LLM-Based Code Generation: An Empirical Study

实证研究规划与编码分离的LLM代码生成，发现强弱规划器/编码器组合可具竞争力。

[阅读原文](https://arxiv.org/abs/2611.04320)

## 内容

arXiv:2611.04320v1 Announce Type: new
Abstract: Planning has been identified as an important factor for improved code generation with Large Language Models (LLMs). However, the interaction between planning capability and coding capability remains largely underexplored, especially when the two capabilities are from different LLMs. In this paper, we conduct the first comprehensive empirical study of planning-coding interaction in LLM-based code generation, where planning and coding are assigned to different LLMs (i.e., planning-coding separation). Specifically, we explore different planner-coder combinations to investigate the effectiveness for coders to utilize planning information from various planners and the impact of further training of coders on planner-coder combinations. Our results demonstrate that almost all planner-coder combinations are as competitive as using the same LLM for planning and coding, and the combination of a stronger planner and a stronger coder typically achieves improved effectiveness. Furthermore, using a large model as the planner paired with a much smaller model as the coder can sometimes be as competitive as using the large model as both the planner and the coder, and further training of the coder can typically boost various planner-coder combinations. These findings provide empirical evidence that planning and coding can be separated to a considerable extent in LLM-based code generation, which may offer a more flexible way to construct code-generation systems.
