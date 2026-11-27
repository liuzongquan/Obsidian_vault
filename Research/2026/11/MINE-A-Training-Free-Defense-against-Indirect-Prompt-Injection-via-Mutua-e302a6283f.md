---
title: "MINE: A Training-Free Defense against Indirect Prompt Injection via Mutual Information and Embedding Variance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34188"
tags: ["MINE", "间接提示注入", "RAG防御"]
---

# MINE: A Training-Free Defense against Indirect Prompt Injection via Mutual Information and Embedding Variance

论文提出免训练MINE，通过最大化相关性和嵌入方差防御RAG间接提示注入，并发布长上下文基准。

[阅读原文](https://arxiv.org/abs/2611.34188)

## 内容

arXiv:2611.34188v1 Announce Type: cross
Abstract: Existing defenses against indirect prompt injection in retrieval-augmented generation (RAG) are inherently reactive: prompt-engineering methods are often overridden by the injected instructions, while supervised detectors must be retrained for each new attack style. We propose a different paradigm: defend by maximizing relevance, not by detecting attacks. Our method, MINE, is training-free and attack-agnostic, and it also serves as a query-conditioned reranker. To evaluate defenses under realistic conditions, we introduce LC-Inj-SQuAD, a long-context benchmark with an average of 4,032 words per context. We evaluate on four datasets spanning short-context QA (Inj-SQuAD, Inj-TriviaQA), long-context QA (LC-Inj-SQuAD), and agent tool-call injection (InjecAgent). Across all four, MINE achieves the best accuracy--security trade-off among training-free defenses. It is also the only defense that stays usable against a fully adaptive attacker, generalizes to agent tool-call injection, and achieves the lowest inference latency on long contexts.
