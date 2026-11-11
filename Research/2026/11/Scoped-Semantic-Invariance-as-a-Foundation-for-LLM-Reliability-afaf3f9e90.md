---
title: "Scoped Semantic Invariance as a Foundation for LLM Reliability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.33267"
tags: ["语义不变性", "知识图谱", "LLM可靠性"]
---

# Scoped Semantic Invariance as a Foundation for LLM Reliability

将LLM一致性形式化为范围化语义不变性，用知识图谱定位不一致热点并选择性接地提升正确率。

[阅读原文](https://arxiv.org/abs/2610.33267)

## 内容

arXiv:2610.33267v2 Announce Type: replace
Abstract: LLMs often answer semantically equivalent queries inconsistently, even when the underlying facts are known. We formalize consistency as semantic invariance over equivalence classes of queries and show that invariance under arbitrary meaning-preserving transformations is undecidable in general. This motivates scoped semantic invariance, where model behavior is evaluated relative to bounded semantic domains.
We operationalize this framework using knowledge graphs (KGs), which act as explicit semantic control structures defining local semantic constraints and grounding contexts. Across the MITRE D3FEND ontology and eight Wikidata- derived domains, we show that inconsistencies are structured rather than random, concentrating in localized hotspot subgraphs organized around recurring TREE, STAR, and CYCLE patterns that remain stable across models and domains.
We further show that selective graph grounding improves correctness and cross-model consistency, while indiscriminate grounding introduces regressions. A layered grounding strategy achieves the strongest monotonicity profile, preserving correct knowledge while reducing inconsistency. Finally, we show that hotspot structures discovered from simple consistency probes transfer to more realistic compositional reasoning tasks.
