---
title: "AuthRank: Scoring Source Credibility to Counter Poisoning in CTI LLM Pipelines"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.20768"
tags: ["AuthRank", "CTI", "投毒防御"]
---

# AuthRank: Scoring Source Credibility to Counter Poisoning in CTI LLM Pipelines

提出基于引用网络的PageRank式可信度评分AuthRank，缓解网络威胁情报LLM流水线中的投毒攻击。

[阅读原文](https://arxiv.org/abs/2510.20768)

## 内容

arXiv:2510.20768v3 Announce Type: replace-cross
Abstract: Large Language Model (LLM) pipelines have become essential for processing Cyber Threat Intelligence (CTI) to quickly extract updated threat information from open source feeds and reports for real time processing. However, these pipelines are susceptible to poisoning attacks, and previously proposed defenses can fail for CTI contexts as cyber threat information is often completely novel, and attackers can easily mimic the stylistic conventions. We propose that the robustness of LLM pipelines can be improved by applying source credibility algorithms on document corpora, using PageRank as an example. We introduce AuthRank, a credibility score computed from citation networks built using explicit citations, LLM-inferred citations, and claim-level entailment, enhanced with time decay and author credibility. Our experiments on the standardized MS MARCO dataset demonstrate improved accuracy under poisoning, and we show proof-of-concept performance on CTI documents and feeds.
