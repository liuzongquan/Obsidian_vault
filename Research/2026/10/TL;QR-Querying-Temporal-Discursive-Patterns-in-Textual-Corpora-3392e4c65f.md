---
title: "TL;QR: Querying Temporal Discursive Patterns in Textual Corpora"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15712"
tags: ["TL;QR", "时序查询", "欧洲议会辩论"]
---

# TL;QR: Querying Temporal Discursive Patterns in Textual Corpora

提出声明式时序查询语言TL;QR，由LLM判断局部谓词、符号引擎做时序聚合，并应用于欧洲议会辩论。

[阅读原文](https://arxiv.org/abs/2610.15712)

## 内容

arXiv:2610.15712v1 Announce Type: new
Abstract: Many questions about large textual corpora concern patterns that unfold over time, such as a political group whose stance on a topic drifts from support to criticism over several years of debates. We present TL;QR (Too Long; Query with logical temporal Reasoning), a declarative query language and open-source engine for finding such temporal discursive patterns. In TL;QR, a single query combines natural-language predicates, whose truth is judged by a Large Language Model (LLM), with regular expressions and the operators of a temporal logic. The LLM answers only local questions about individual text passages; a symbolic engine then aggregates these judgments over time and links every match to the recorded passages and predicate decisions behind it. With this division of labor, the temporal and relational reasoning stays exact and auditable even over long time horizons. In addition, when a query includes a regular-expression pre-filter, only a small fraction of the corpus ever reaches the LLM. On a suite of controlled synthetic benchmarks with temporally and semantically complex patterns, TL;QR is substantially more accurate than LLM-only baselines. In a case study on ten years of European Parliament debates (442,593 multilingual speeches), TL;QR identifies candidate shifts in the political groups' stances on the GDPR privacy regulation.
