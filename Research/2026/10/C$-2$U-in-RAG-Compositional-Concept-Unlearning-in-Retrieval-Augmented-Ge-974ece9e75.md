---
title: "C$^2$U in RAG: Compositional Concept Unlearning in Retrieval-Augmented Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29223"
tags: ["C2U", "概念遗忘", "RAG"]
---

# C$^2$U in RAG: Compositional Concept Unlearning in Retrieval-Augmented Generation

提出C2U在固定编码器和索引下做查询侧组合概念遗忘，降低RAG目标概念命中率。

[阅读原文](https://arxiv.org/abs/2610.29223)

## 内容

arXiv:2610.29223v1 Announce Type: new
Abstract: Retrieval-augmented generation can expose unwanted concepts through retrieved evidence even when the generator is moderated. We study query-side concept suppression with a fixed encoder and document index. Compositional Concept Unlearning (C$^2$U) routes a profile-derived direction through an augmented atom bank, adding only a bounded edited-minus-original delta to the raw query. Across five datasets, four encoders, and three seeds, the validation-selected configuration reduces pooled binary target Hit@5 by 4.25 percentage points with non-positive control degradation and target-exposure changes. Under the evaluated query transforms, it suppresses target density without increasing budgeted control-query exposure. Separately, ArXiv four-concept composition improves over an averaged-direction comparator after independent validation gates and first-use test evaluation.
