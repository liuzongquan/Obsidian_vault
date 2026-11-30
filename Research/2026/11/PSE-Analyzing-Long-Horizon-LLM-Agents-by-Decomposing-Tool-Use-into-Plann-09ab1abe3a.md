---
title: "PSE: Analyzing Long-Horizon LLM Agents by Decomposing Tool Use into Planning, Selection, and Execution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36134"
tags: ["PSE框架", "工具规划", "长程Agent"]
---

# PSE: Analyzing Long-Horizon LLM Agents by Decomposing Tool Use into Planning, Selection, and Execution

论文提出PSE框架把工具使用拆为规划、选择、执行，逐一替换弱模型后发现规划环节是长程Agent成败的主要瓶颈。

[阅读原文](https://arxiv.org/abs/2611.36134)

## 内容

arXiv:2611.36134v1 Announce Type: new
Abstract: LLM agents solve complex tasks through long-horizon interactions with APIs and tools. Existing evaluations primarily measure end-to-end task success or assess individual tool-use capabilities separately, leaving their downstream effects on task completion less understood. Meanwhile, growing efforts to improve tool use across complex tasks highlight the need to identify which capabilities most affect overall performance. We introduce PSE, a controlled evaluation framework that decomposes the agent loop into three atomic capabilities: tool planning, tool selection, and tool execution. We substitute a weaker LLM in one component at a time while keeping the others fixed and evaluate final task success. Our results show that replacing the planning component causes the largest overall decline in task success, suggesting that tool planning is a key performance bottleneck. We further observe substantial performance gains from adding domain instructions, suggesting that effective tool planning is closely related to an LLM's understanding of domain-specific workflows. These findings suggest directions for future LLM agent development and optimization.
