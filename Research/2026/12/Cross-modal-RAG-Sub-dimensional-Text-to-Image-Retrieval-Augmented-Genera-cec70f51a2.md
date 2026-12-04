---
title: "Cross-modal RAG: Sub-dimensional Text-to-Image Retrieval-Augmented Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.21956"
tags: ["跨模态RAG", "子维度检索", "文生图"]
---

# Cross-modal RAG: Sub-dimensional Text-to-Image Retrieval-Augmented Generation

将查询与图像分解为子维度，用稀疏加稠密混合检索提升组合式文生图质量。

[阅读原文](https://arxiv.org/abs/2505.21956)

## 内容

arXiv:2505.21956v5 Announce Type: replace-cross
Abstract: Text-to-image generation increasingly demands access to domain-specific, fine-grained, and rapidly evolving knowledge that pretrained models cannot fully capture, necessitating the integration of retrieval methods. Existing Retrieval-Augmented Generation (RAG) methods attempt to address this by retrieving globally relevant images, but they fail when no single image contains all desired elements from a complex user query. We propose Cross-modal RAG, a novel framework that decomposes both queries and images into sub-dimensional components, enabling subquery-aware retrieval and generation. Our method introduces a hybrid retrieval strategy, combining a sub-dimensional sparse retriever with a dense retriever, to identify a Pareto-optimal set of images, each contributing complementary aspects of the query. During generation, a multimodal large language model is guided to selectively condition on relevant visual features aligned to specific subqueries for subquery-aware image synthesis. Extensive experiments on MS-COCO, Flickr30K, WikiArt, CUB, and ImageNet-LT demonstrate that Cross-modal RAG significantly outperforms existing baselines in the retrieval and further contributes to generation quality, while maintaining high efficiency.
