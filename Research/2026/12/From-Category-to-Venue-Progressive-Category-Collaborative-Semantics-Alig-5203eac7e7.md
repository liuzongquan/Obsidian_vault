---
title: "From Category to Venue: Progressive Category-Collaborative Semantics Aligned Generative POI Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41578"
tags: ["POI推荐", "语义对齐", "AlignGPR"]
---

# From Category to Venue: Progressive Category-Collaborative Semantics Aligned Generative POI Recommendation

提出AlignGPR用类别协同语义标识与多级对齐做生成式POI推荐，MRR最高提升15.99%。

[阅读原文](https://arxiv.org/abs/2611.41578)

## 内容

arXiv:2611.41578v2 Announce Type: replace-cross
Abstract: Next Point-of-Interest (POI) recommendation is a fundamental task in location-based services. Recently, large language model (LLM)-based generative methods have shown promising progress. However, existing LLM-based methods often overlook POI categories as direct carriers of user mobility intents and neglect collaborative semantics between users and POIs, leading to a disconnect between users' mobility intents and their behavioral patterns. To address this issue, we propose AlignGPR, a progressive collaborative-semantic aligned framework for LLM-based generative POI recommendation, which captures the deep semantic association of POI category $\rightarrow$ mobility intent $\rightarrow$ behavioral pattern. AlignGPR introduces Dual Category-Collaborative Tokenization to encode category knowledge and collaborative signals into POI and user semantic identifiers (SIDs) via residual quantization. The resulting SID prefixes largely preserve category semantics, while collaborative signals enable fine-grained discrimination for autoregressive generation from user intent to specific POIs. AlignGPR further introduces Progressive Multi-level LLM Alignment, which extends the LLM vocabulary with SIDs and progressively aligns the LLM through concept-level index-language grounding, knowledge-level trajectory preference understanding, and task-level generative POI prediction. Experiments on three real-world datasets show that AlignGPR consistently outperforms the strongest baseline, improving MRR by up to 15.99% with only supervised fine-tuning on a 1.5B LLM.
