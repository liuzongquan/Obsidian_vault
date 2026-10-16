---
title: "Definition Grounding in Theory-Level Auto-formalization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19223"
tags: ["定义接地", "Lean形式化", "ReuseBench"]
---

# Definition Grounding in Theory-Level Auto-formalization

提出定义接地方法持续评判修正形式化定义，定义兼容率平均可提升至 77.5%，并构建 ReuseBench。

[阅读原文](https://arxiv.org/abs/2610.19223)

## 内容

arXiv:2610.19223v1 Announce Type: new
Abstract: LLM-based auto-formalization systems can now generate formally verified Lean code at unprecedented rates. However, a formalization advances mathematical research only when further mathematical results can be built on it, especially when its definitions and helper lemmas are general enough to be imported and used idiomatically. We propose definition grounding, where definition formalizations are continuously judged and revised, as a method to ensure formalization quality. We find that agents formalizing definitions from textbook text often produce definitions that later statements cannot use, and only 25%-50% of their definition sets are compatible with all later statements. However, clarifying the informal definitions can improve this rate up to 77.5% averaged over all models. Furthermore, stating a small set of basic properties without proving them can improve model judges' capability to detect definitions with compatibility issues, at only about 11% of the definition formalization cost. These results are verified with ReuseBench, a benchmark we curated for formalizing new mathematical fields and theories.
