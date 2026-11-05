---
title: "On Turn-Level Best-of-N Sampling for Scaling LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06868"
tags: ["Best-of-N", "生成-选择", "LLM智能体"]
---

# On Turn-Level Best-of-N Sampling for Scaling LLM Agents

研究turn级best-of-N采样的生成-选择框架，在长程终端任务上准确率提升5-10%。

[阅读原文](https://arxiv.org/abs/2611.06868)

## 内容

arXiv:2611.06868v1 Announce Type: new
Abstract: In this work, we evaluate a simple inference-time scaling approach based on \textit{turn-level best-of-N sampling} (\method) for large language model (LLM) agents on complex, long-horizon tasks. We instantiate this using a \textit{generator-selector} framework with two LLMs; at each turn, a \emph{generator} model generates $N$ candidate actions and a \emph{selector} model selects one of them, which is then executed in the environment. This paper is closely related to the work of \cite{zainullina2025guided} who used critic models for guided search at inference time. Different from their work, we evaluate if off-the-shelf, open-weight LLMs can be effective at comparing different candidate actions directly. Experiments on long-horizon terminal tasks show that \method can lead to significant performance improvements, both in terms of accuracy (5--10\%) and consistency across repeated attempts. Analysis of agent trajectories reveal a shift in agent behaviour towards desirable patterns such as reduction in number of attempts to solve the task, improved task instruction following, debugging and testing.
