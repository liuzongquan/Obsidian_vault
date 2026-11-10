---
title: "OGDA: Ontology-Grounded Data Agents for Reliable Analysis over Heterogeneous Data Lakes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12114"
tags: ["OGDA", "数据智能体", "本体建模"]
---

# OGDA: Ontology-Grounded Data Agents for Reliable Analysis over Heterogeneous Data Lakes

OGDA用智能体假设检验构建紧凑本体作为数据湖表示，在KramaBench与DiscoveryBench上最高超基线10.82点。

[阅读原文](https://arxiv.org/abs/2611.12114)

## 内容

arXiv:2611.12114v1 Announce Type: new
Abstract: Full-pipeline data analysis over real-world data lakes requires LLM agents to locate and integrate information across large collections of tables with different schemas. Existing data agents follow task-specific exploration, which exhausts the context window in massive lakes. As the context fills, the agent's reasoning degrades, leading it to locate and process incorrect data files. These errors propagate into the final answer. To overcome these limitations, we introduce Ontology-Grounded Data Agent (OGDA), which utilizes a compact ontology to reduce exploration overhead and constrain data processing. OGDA constructs the ontology through agentic hypothesis testing. At each step, a proposer agent induces schemas, concepts, and relations from raw sources, and a verifier checks each proposal against the underlying data. During task execution, the ontology serves as a representation of the data lake for the agent to explore. Every data-processing action is constrained by a task graph, which the agent can extend only after observing the semantic meaning of the data. Across KramaBench and DiscoveryBench with three LLM backbones, OGDA outperforms the strongest baselines by up to 10.82 points. These results suggest that explicitly modeling the data lake is a key step toward reliable end-to-end data agents.
