---
title: "DispatchRAG: Grounding Emergency Dispatch Decisions in Real-World Protocols from Traffic Accident Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.23132"
tags: ["DispatchRAG", "事故调度", "RAG"]
---

# DispatchRAG: Grounding Emergency Dispatch Decisions in Real-World Protocols from Traffic Accident Video

提出基于日本交通事故响应协议的DispatchRAG决策支持框架，用VLM加RAG检索给出急救调度建议并构建配套数据集。

[阅读原文](https://arxiv.org/abs/2607.23132)

## 内容

arXiv:2607.23132v2 Announce Type: replace
Abstract: Assessing the severity of a traffic accident scenario is important to decide which emergency service to dispatch. Missing an ambulance dispatch on a pedestrian accident is a fatal issue that can lead to death. Recently, Vision-Language Models (VLMs) have been a promising tool for accident reasoning, yet many VLMs are not grounded in real-life accident response protocols, making them not usable in accident severity assessment off-the-shelf. We introduced DispatchRAG, a decision-support framework grounded in real-life Japanese traffic-accident response protocols, designed to assist emergency dispatchers by using VLMs to generate an appropriate emergency response recommendation during an emergency scenario. Utilizing a RAG-based retrieval mechanism to retrieve the most relevant accident protocol and an LLM-powered reasoner to suggest the most proper response. To support evaluation, we introduce Accident Dispatch Dataset, a comprehensive dataset of accident assessment and emergency response according to Japanese accident response protocols adapted from the MM-AU dataset. We validate our framework on the Accident Dispatch Dataset, showing strong performance across various accident scenarios compared to the baseline VLM, pointing toward a decision-support tool that can help autonomous vehicles and human dispatchers respond faster to both their own and nearby accidents.
