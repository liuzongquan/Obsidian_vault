---
title: "BobFlow: Towards Human-Agent Collaborative Data Science Using Dataflows"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05761"
tags: ["BobFlow", "数据流", "数据分析智能体"]
---

# BobFlow: Towards Human-Agent Collaborative Data Science Using Dataflows

提出BobFlow，以数据流为抽象结合ReAct让智能体构建可检查分析流程，推理成本降至约1/3。

[阅读原文](https://arxiv.org/abs/2611.05761)

## 内容

arXiv:2611.05761v1 Announce Type: cross
Abstract: Recent advances in large language models (LLMs) have established human-agent collaboration as a promising paradigm for data science. Effective collaboration requires a shared computational abstraction that enables agents to reason about processing logic while allowing human analysts to understand, guide, and refine the analysis. Although scripts written in Python or SQL provide precise control, their syntax and execution details can be difficult for analysts to understand and modify. In this paper, we argue that dataflows are an effective abstraction for human-agent collaboration in data science. We introduce BobFlow, a system that combines the dataflow abstraction with the ReAct paradigm. It enables agents to iteratively construct and execute dataflows for data science tasks while allowing analysts to inspect the analysis and provide feedback. Our user study shows that BobFlow helps analysts understand, inspect, and verify agent-generated analyses. A thorough experimental evaluation across proprietary and open-weight LLMs shows accuracy score gains of up to 18.6 points at just over 1/3 of a script-based ReAct agent's inference cost.
