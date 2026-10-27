---
title: "Repetition over Diversity: High-Signal Data Filtering for Sample-Efficient German Language Modeling"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.28075"
tags: ["Boldt", "数据过滤", "德语模型"]
---

# Repetition over Diversity: High-Signal Data Filtering for Sample-Efficient German Language Modeling

对5亿德语网页文档分层过滤，多轮重复高质量子集优于单遍多样化训练，开源Boldt系列模型。

[阅读原文](https://arxiv.org/abs/2604.28075)

## 内容

arXiv:2604.28075v3 Announce Type: replace
Abstract: Recent research has shown that filtering massive English web corpora into high-quality subsets significantly improves training efficiency. However, for high-resource non-English languages like German, French, or Japanese, aggressive filtering creates a strategic dilemma: should practitioners prioritize diversity by training once on large amounts of lightly filtered web data, or prioritize quality by strictly filtering for a high-quality core and repeating it over multiple epochs? We investigate this trade-off for German by applying hierarchical quality filters to 500M web documents, comparing multi-epoch training on filtered subsets against single-pass training on a diverse corpus. Our experiments across multiple model scales and token budgets show that repeating high-quality data consistently outperforms single-pass training on larger, less filtered sets. Notably, the performance gap persists even after 7 epochs. Our findings suggest that for non-English LLMs, semantic concentration through quality filtering offers a more viable path to efficient language modeling than simply maximizing unique data volume. We release our German language models (called Boldt), as well as our cleaned evaluation benchmarks to the research community. Our experiments indicate that they achieve state-of-the-art results despite training on 10-360x fewer tokens than comparable models.
