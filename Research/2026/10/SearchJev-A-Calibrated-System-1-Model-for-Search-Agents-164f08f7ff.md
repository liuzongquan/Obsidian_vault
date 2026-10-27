---
title: "SearchJev: A Calibrated System-1 Model for Search Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.05107"
tags: ["SearchJev", "搜索Agent", "5.2倍提速"]
---

# SearchJev: A Calibrated System-1 Model for Search Agents

提出校准的System-1模型SearchJev，以选项打分替代自回归生成，在同规模对比中决策速度提升5.2-5.3倍、校准误差降低41-74%。

[阅读原文](https://arxiv.org/abs/2610.05107)

## 内容

arXiv:2610.05107v2 Announce Type: replace-cross
Abstract: Search agents repeatedly make short decisions about relevance, evidence sufficiency, and search actions. Using generative language models for these decisions introduces latency and unreliable confidence. We present SearchJev, a calibrated System-1 model that separates search decisions from System-2 reasoning and generation. Given a search state and a decision schema, SearchJev scores legal options without autoregressive output generation. We propose Soft-Label Learning for Calibrated Decisions (SLCD) to learn decision probabilities from uncertain supervision and improve the reliability of decision confidence. In a dual-system search agent, SearchJev handles short decisions and delegates uncertain judgments to System 2, which retains planning, query generation, and answer composition. We also introduce SearchDecision-Bench, a benchmark unifying six types of search decisions for training and evaluation. On SearchDecision-Bench, SearchJev improves decision quality over same-size Qwen3.5 autoregressive models, achieves 5.2-5.3 times faster decisions, and reduces average expected calibration error by 41-74%. On BrowseComp-Plus, the dual-system agents achieve a 3.7-4.7 times speedup in active search time while improving answer accuracy from 45% to up to 54%.
