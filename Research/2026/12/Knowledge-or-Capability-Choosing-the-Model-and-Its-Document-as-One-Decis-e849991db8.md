---
title: "Knowledge or Capability? Choosing the Model and Its Document as One Decision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00339"
tags: ["Knowcap", "模型路由", "文档加载"]
---

# Knowledge or Capability? Choosing the Model and Its Document as One Decision

提出Knowcap，将模型路由与文档加载合并为一次决策，接受率最高提升17.5点。

[阅读原文](https://arxiv.org/abs/2612.00339)

## 内容

arXiv:2612.00339v1 Announce Type: new
Abstract: Efficiency is the key to making agentic systems built on large language models (LLMs) affordable at scale. In this paper, we tackle a combination that is crucial to this goal: routing each request to a suitable LLM, and loading the right knowledge into its prompt, such as a document or a skill file. The two interact, because the same document can help one LLM and harm another. However, existing systems face two key limitations: (i) a router chooses the LLM before it sees the document's effect; and (ii) joint methods judge a new document by its description alone, or always load it, even when it harms the chosen LLM. To address these limitations, we propose Knowcap, a framework that makes the two choices as one purchase and is designed to wrap around any existing router and retriever. We estimate what a document adds to each LLM, not only how relevant it looks, for documents seen in training and new ones. We prove that, under stated assumptions, our loss against the best choice vanishes as every choice gathers data, while a two-step design keeps a loss where its first step rules out that choice. We evaluate Knowcap in twelve settings across six domains. Wrapped around the strongest of four published routers, it gains up to 17.5 points of accept rate over that router followed by a threshold. A stronger router does not close this gap, because it ranks the LLMs without the document. When new documents arrive, Knowcap still gains up to 9.5 points over a router followed by a threshold.
