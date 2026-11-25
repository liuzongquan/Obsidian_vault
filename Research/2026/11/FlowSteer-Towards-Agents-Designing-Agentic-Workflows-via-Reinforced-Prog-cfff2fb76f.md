---
title: "FlowSteer: Towards Agents Designing Agentic Workflows via Reinforced Progressive Canvas Editing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.01664"
tags: ["FlowSteer", "工作流设计", "画布编辑"]
---

# FlowSteer: Towards Agents Designing Agentic Workflows via Reinforced Progressive Canvas Editing

提出FlowSteer让智能体端到端设计可执行工作流，通过强化渐进画布编辑在12个数据集上优于基线。

[阅读原文](https://arxiv.org/abs/2602.01664)

## 内容

arXiv:2602.01664v5 Announce Type: replace
Abstract: In recent years, agentic workflows have been widely applied to solve complex human tasks. However, existing workflow construction still faces key challenges, including human-dependent workflow construction, the lack of graph-level execution feedback, and the inability to repair errors in-loop during long-horizon construction. To address these challenges, we propose FlowSteer, a new paradigm of Agent Designing Agentic Workflows - a single agent itself end-to-end designs the workflow that a downstream executor runs. To support this paradigm, we introduce the Workflow Canvas, a novel executable graph-state environment that returns syntax-checked execution feedback for every atomic edit. Built on the canvas, we further propose Reinforced Progressive Canvas Editing, in which a lightweight policy agent issues one atomic edit per turn conditioned on real canvas feedback, and is trained end-to-end via reinforcement learning. Moreover, FlowSteer provides a plug-and-play framework that supports diverse operator libraries and interchangeable LLM backends. Experimental results on twelve datasets show that FlowSteer significantly outperforms baselines across various tasks. Our code is available at https://anonymous.4open.science/r/FlowSteer-9B2E.
