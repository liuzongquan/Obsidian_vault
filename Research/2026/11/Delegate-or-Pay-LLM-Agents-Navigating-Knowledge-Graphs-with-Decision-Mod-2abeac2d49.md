---
title: "Delegate or Pay: LLM Agents Navigating Knowledge Graphs with Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37204"
tags: ["KGQA", "决策模型", "token节省"]
---

# Delegate or Pay: LLM Agents Navigating Knowledge Graphs with Decision Models

让LLM规划导航、决策模型负责关系筛选，在四个Freebase基准上性能接近最强基线而LLM读取token少4至6倍。

[阅读原文](https://arxiv.org/abs/2611.37204)

## 内容

arXiv:2611.37204v1 Announce Type: cross
Abstract: In agentic knowledge graph question answering (KGQA), an LLM agent finds the answer to a question by navigating the graph step by step, reading the relations of each entity it visits and the facts they lead to. Since the LLM both directs the search and reads everything it returns, it carries the whole load on its own. Yet much of this load results in wasted tokens, because many entities have hundreds of relations, and choosing the ones that fit the question is often too trivial to deserve an expensive LLM. Existing approaches still leave these choices to the LLM and only control how much it reads, either pruning the candidates at the risk of discarding the answer, or showing them all and paying for every token. We propose a third option and delegate the choices to a decision model. Such a model is well suited to this task, as it understands the context like an LLM and chooses among given options, such as which relation fits or whether a row meets a condition, at a fraction of the cost. In our agent, an LLM navigator plans the search through four tools and sees only a compact summary of each result, while the decision model behind the tools does the reading. Evaluations on four Freebase benchmarks indicated that our agent achieves performance comparable to Search-on-Graph, the strongest training-free agent, while its LLM reads 4 to 6 times fewer tokens. The larger the neighborhoods it explores, the larger the saving.
