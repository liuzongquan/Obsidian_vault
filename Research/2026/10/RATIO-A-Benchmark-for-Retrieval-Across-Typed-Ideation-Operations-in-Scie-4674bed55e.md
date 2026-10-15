---
title: "RATIO: A Benchmark for Retrieval Across Typed Ideation Operations in Scientific Literature"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.27394"
tags: ["RATIO", "科学文献检索", "构思操作"]
---

# RATIO: A Benchmark for Retrieval Across Typed Ideation Operations in Scientific Literature

提出RATIO基准，将检索相关性定义为Address、Broaden、Specify三种构思操作，覆盖数百万篇CS全文论文，操作特定微调显著提升检索器。

[阅读原文](https://arxiv.org/abs/2608.27394)

## 内容

arXiv:2608.27394v4 Announce Type: replace
Abstract: Retrieved scientific literature can serve as inspiration for both human and AI scientists. Inspiration can take different forms: prior work may directly suggest how to address a problem, or surface directions at different levels of abstraction---zooming out to a more general view or zooming in to a concrete realization. We introduce RATIO (Retrieval Across Typed Ideation Operations), a large-scale benchmark in which relevance is defined by three operations which we name ideation moves: Address retrieves potential approaches for stated problems, Broaden retrieves more general formulations, and Specify retrieves concrete instantiations. RATIO is constructed from millions of full-text scientific papers across CS literature via a general recipe that extends discourse-marker distant supervision---previously used only for classification---to corpus-scale retrieval, combined with extensive LLM and human vetting. Experiments show that operation-specific fine-tuning substantially boosts retrievers and LLM reranking helps further, but much room for improvement remains. Researchers blind to condition found the fine-tuned retriever's candidates more useful as inspirations. RATIO provides a scalable training and evaluation framework for retrieval components that support literature-grounded ideation, opening up new research avenues in scientific inspiration retrieval. We release full data, code, models, and annotations.
