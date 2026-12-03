---
title: "Molecular Strings for LLM Reasoning: Unit-Query Alignment and Representational Locality as Design Principles"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40429"
tags: ["LAUGHS", "分子表示", "LLM化学推理"]
---

# Molecular Strings for LLM Reasoning: Unit-Query Alignment and Representational Locality as Design Principles

提出单元-查询对齐与表示局部性两原则并实现LAUGHS分子串，编辑精确匹配从48.4%提升到64.8%。

[阅读原文](https://arxiv.org/abs/2611.40429)

## 内容

arXiv:2611.40429v2 Announce Type: replace-cross
Abstract: Molecular strings interface chemical structures with large language models (LLMs), yet the features supporting molecular reasoning remain unclear. We propose two design principles: unit-query alignment, whereby units correspond to queried chemical concepts, and representational locality, whereby structural edits remain local in the string. We instantiate both in LAUGHS, a hierarchy of named moieties with explicit linkers, locants and unit boundaries. In instruction-guided editing, LAUGHS raised exact-match accuracy from 48.4% for SMILES to 64.8%, reaching 75.0% with a locality-preserving variant. Introducing query-aligned units improved substructure recognition while reducing generated tokens by up to 70%. LAUGHS also strengthened property-guided redesign, particularly for complex molecules, and produced more high-scoring trajectories on the harder objectives in oracle-guided optimization. Controlled changes to serialization and naming probe the respective contributions of locality and alignment, supporting them as testable criteria for molecular representation design with potential relevance to other structured scientific data.
