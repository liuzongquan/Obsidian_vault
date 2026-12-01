---
title: "ANTIDOTE: A Defense Harness for Retrieval Diversification and Evidence Consolidation in Agentic Recommender Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40294"
tags: ["ANTIDOTE", "智能体推荐", "评论注入"]
---

# ANTIDOTE: A Defense Harness for Retrieval Diversification and Evidence Consolidation in Agentic Recommender Systems

提出智能体推荐系统防御框架Antidote，提升检索多样性并抵御评论文本操纵。

[阅读原文](https://arxiv.org/abs/2611.40294)

## 内容

arXiv:2611.40294v1 Announce Type: cross
Abstract: Agentic recommender systems operate as proxies to bridge users with platforms. They receive requests and construct recommendations by actively querying external tools to retrieve candidates and gather evidence for reranking. However, reliance on externally retrieved candidates and review evidence introduces two distinct failure modes in the retrieve-then-rerank pipeline: limited candidate exposure at retrieval and susceptibility to review-text manipulation during reranking. To systematically investigate these issues, we construct an Agentic Recommender Systems Benchmark, ARSBench, demonstrating that retrieval-stage diversity deficits constrain downstream brand and feature coverage, while injected attribute-free subjective text can manipulate product rankings. To address these issues, we propose Antidote, a defense harness designed for agentic recommender systems. It employs a Forage module to probe locally underrepresented features and broaden candidate exposure, alongside a Sieve module that consolidates attribute-grounded claims to limit evidence-volume amplification during reranking. Extensive experiments across a vanilla LLM and four agentic recommenders show that Antidote improves retrieval diversity and recommendation quality while mitigating ranking manipulation under review-text injection attacks.
