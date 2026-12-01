---
title: "AdaNav: Query-Adaptive Multi-Granularity Navigation for Long Document Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41129"
tags: ["AdaNav", "长文档理解", "多粒度导航"]
---

# AdaNav: Query-Adaptive Multi-Granularity Navigation for Long Document Understanding

提出AdaNav查询自适应树导航框架，在MMLongBench-Doc上较开源VLM智能体提升超5%。

[阅读原文](https://arxiv.org/abs/2611.41129)

## 内容

arXiv:2611.41129v1 Announce Type: new
Abstract: Long document understanding remains challenging for Vision-Language Models (VLMs) due to the need to locate relevant information across dozens of pages with diverse content types like text, tables, and figures. Existing embedding-based retrieval methods can miss relevant pages when the query-evidence relation is compositional. Embedding-free approaches avoid this by feeding all pages to VLMs, but incur high inference cost. Neither exploits the inherent hierarchical structure of documents for efficient navigation. In this paper, we propose AdaNav, an adaptive tree-based navigation framework for visual question answering in long documents. AdaNav constructs a multimodal document tree that hierarchically organizes sections, pages, and visual elements, enabling structured navigation without embedding retrieval models. We design the navigator to adapt the retrieval granularity to the question ensuring that content queries navigate from sections to pages in a coarse-to-fine manner. To support this, we build a multi-agent system with a question router and specialized navigators that differ in their action spaces, enabling traversal of the multimodal tree at the appropriate granularity. Experiments on MMLongBench-Doc demonstrate that AdaNav outperforms existing open-source VLM-based agent systems by over 5% accuracy without requiring embedding models. Compared to embedding-free approaches, AdaNav retrieves fewer pages through tree-structured navigation. Our results show that heterogeneous tree representations with query-adaptive navigation offer an effective alternative to both paradigms for multimodal long document understanding.
