---
title: "Typed-Centrality Grounding for Agentic GraphRAG: A Symbolic Approach for Agentic Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09414"
tags: ["GraphRAG", "类型化中心性", "知识图谱"]
---

# Typed-Centrality Grounding for Agentic GraphRAG: A Symbolic Approach for Agentic Reasoning

论文提出基于类型化中心性的符号层为智能体 GraphRAG 提供确定性知识，在真实 POLE 数据集上提升回答一致性。

[阅读原文](https://arxiv.org/abs/2611.09414)

## 内容

arXiv:2611.09414v1 Announce Type: new
Abstract: Knowledge Graphs (KGs) and Large Language Models (LLMs) represent two approaches for knowledge representation and reasoning over heterogeneous data. Recent research has explored their integration through Graph Retrieval-Augmented Generation (GraphRAG) systems, which use KGs to provide structured context to LLMs. However, existing GraphRAG approaches treat KGs as homogeneous graphs and rely on textual similarity between the input prompt and the context, rather than using it as a source of deterministic knowledge.
This work proposes an agent-based GraphRAG system that introduces a symbolic layer to integrate deterministic reasoning alongside text similarities. This approach is based on the definition of typed centralities for KGs, where centrality measures are computed separately for each specific KG's class. This information is used to construct a symbolic representation that is provided to the LLM as a deterministic source. The proposed system was mathematically validated and evaluated on a real-world POLE (Person, Object, Location, Event) dataset, comparing reasoning and information retrieval with and without the symbolic layer. The results indicate that the our approach leads to responses that are more consistent with the context, improving the generated outputs.
