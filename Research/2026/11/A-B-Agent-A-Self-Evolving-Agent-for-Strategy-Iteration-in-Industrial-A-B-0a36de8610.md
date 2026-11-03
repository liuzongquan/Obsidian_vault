---
title: "A/B Agent: A Self-Evolving Agent for Strategy Iteration in Industrial A/B Testing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.04625"
tags: ["A/B Agent", "推荐策略", "GMV提升4.829%"]
---

# A/B Agent: A Self-Evolving Agent for Strategy Iteration in Industrial A/B Testing

提出闭环自演化A/B智能体，用层级经验树与Tree-RAG生成策略并据线上反馈自我迭代，真实短视频电商推荐GMV提升4.829%。

[阅读原文](https://arxiv.org/abs/2608.04625)

## 内容

arXiv:2608.04625v2 Announce Type: replace
Abstract: Industrial recommendation strategy iteration heavily relies on large-scale A/B experimentation. Traditional tuning requires experts to repeatedly design strategies, configure experiments, analyze results, and adjust parameters, making the process labor-intensive and time-consuming. Meanwhile, valuable knowledge from historical experiments is often fragmented, making systematic reuse difficult through manual expert effort alone. Existing RAG agents partially alleviate this burden by retrieving prior strategies, but typically organize experience in a flat manner, overlooking the hierarchical relationships among business scenarios, recommendation stages, optimization objectives, and experimental contexts. This often results in mismatched retrieval and limited cross-scenario transfer, while preventing agents from continuously refining strategies and parameters through sequential A/B feedback. To address these limitations, we propose \textbf{\ourname}, a closed-loop A/B agent for industrial recommendation strategy optimization. The framework comprises three tightly coupled core components: \textit{Historical Strategy Knowledge Organization}, \textit{Autonomous Target-Aware Strategy Generation}, and \textit{Experiment-Guided Strategy Self-Evolution}. It organizes historical strategies into a hierarchical experience tree, retrieves transferable evidence through multi-path Tree-RAG to generate executable strategies, and continuously analyzes online A/B feedback to guide autonomous tuning and update the experience tree for self-evolution. Extensive offline and online evaluations demonstrate its effectiveness, including a \textbf{4.829%} improvement in GMV in a real-world short-video e-commerce recommendation system while maintaining positive gains across all guardrail metrics.
