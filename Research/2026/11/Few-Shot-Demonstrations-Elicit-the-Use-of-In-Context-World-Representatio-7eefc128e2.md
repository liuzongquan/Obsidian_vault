---
title: "Few-Shot Demonstrations Elicit the Use of In-Context World Representations in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.24352"
tags: ["少样本示例", "世界表示", "ARC-AGI"]
---

# Few-Shot Demonstrations Elicit the Use of In-Context World Representations in LLMs

发现少样本示例可促使LLM使用上下文世界表示，线性探针显示表示位移并提升ARC-AGI与网页任务表现。

[阅读原文](https://arxiv.org/abs/2609.24352)

## 内容

arXiv:2609.24352v2 Announce Type: replace
Abstract: Large language models (LLMs), when acting as agents, are expected to take observed data in context, infer the latent state space underlying the world, and leverage it for downstream prediction. However, prior work demonstrated that LLMs struggle to use representations learned in context on a graph tracking task, where the model needs to construct a representation of the graph governing data generation process and use it for subsequent predictions. In this paper, we show that extending this to few-shot settings, where each demonstration is generated from a different world with either the same or different graph topologies, enhances its prediction on 9 models from 7 model families. To understand this improvement, we linearly probe a low-dimensional world representation that encodes graph information in the hidden states. Notably, we find that few-shot demonstrations relocate the world representation and increase its predictive use. Specifically, for each model, these world representations shift in directions nearly orthogonal to their original subspace, and interventions on these representations selectively impair performance more than interventions on other subspaces. Consistent with this insight, we show that few-shot demonstrations with observations from different worlds improve performance on ARC-AGI-1&2, web agent tasks, and Othello. Our findings elucidate the role and internal mechanisms of few-shot demonstrations in in-context world modeling and provide implications for their further improvement.
