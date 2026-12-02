---
title: "MGRetrieval: Memory-Guided Reflective Retrieval for Long-Term Dialogue Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.27437"
tags: ["MGRetrieval", "记忆检索", "对话智能体"]
---

# MGRetrieval: Memory-Guided Reflective Retrieval for Long-Term Dialogue Agents

MGRetrieval按查询意图构建渐进记忆检索区域，在LoCoMo上提升长期对话代理并降低token成本。

[阅读原文](https://arxiv.org/abs/2605.27437)

## 内容

arXiv:2605.27437v2 Announce Type: replace-cross
Abstract: Memory retrieval is essential for long-term dialogue agents, as the retrieved results directly determine whether the agent can generate accurate and coherent responses. Existing agents typically rank memory items according to their semantic similarity to the complete query and select the top-ranked results. However, queries often contain answer-irrelevant content, which can introduce ranking bias and cause critical memories to be ranked below superficially related ones. Recent methods use reflective mechanisms to assess the retrieved results and perform additional retrieval when necessary. Nevertheless, they still rely on the same underlying retrieval strategy, while repeated retrieval introduces substantial overhead. To address these limitations, we propose MGRetrieval, a progressive retrieval method through intent-specific memory regions for long-term dialogue agents. MGRetrieval first extracts cues that represent the query intent and uses them to construct local retrieval regions with gradually relaxed constraints. By retrieving from intent-relevant regions instead of globally ranking the entire memory bank, MGRetrieval reduces the ranking bias caused by matching the complete query. It then traverses these regions from specific to broad, progressively retaining critical memories and assessing whether the accumulated information is sufficient for answering. Retrieval terminates once sufficient information has been collected, avoiding repeated searches over the entire memory bank and reducing redundant memory matching. Experiments on LoCoMo show that MGRetrieval achieves the strongest overall performance among the evaluated retrieval baselines. It also consistently improves three representative memory systems while substantially reducing their token costs. The code can be found in https://anonymous.4open.science/r/MGRetrieval.
