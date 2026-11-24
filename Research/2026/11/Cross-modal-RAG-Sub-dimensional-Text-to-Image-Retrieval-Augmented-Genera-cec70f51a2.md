---
title: "Cross-modal RAG: Sub-dimensional Text-to-Image Retrieval-Augmented Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.21956"
tags: ["Cross-modal", "子维度检索", "图像生成"]
---

# Cross-modal RAG: Sub-dimensional Text-to-Image Retrieval-Augmented Generation

提出Cross-modal RAG，将查询与图像分解为子维度并混合检索，用于子查询感知的图像生成。

[阅读原文](https://arxiv.org/abs/2505.21956)

## 内容

arXiv:2505.21956v4 Announce Type: replace-cross
Abstract: Text-to-image generation increasingly demands access to domain-specific, fine-grained, and rapidly evolving knowledge that pretrained models cannot fully capture, necessitating the integration of retrieval methods. Existing Retrieval-Augmented Generation (RAG) methods attempt to address this by retrieving globally relevant images, but they fail when no single image contains all desired elements from a complex user query. We propose Cross-modal RAG, a novel framework that decomposes both queries and images into sub-dimensional components, enabling subquery-aware retrieval and generation. Our method introduces a hybrid retrieval strategy, combining a sub-dimensional sparse retriever with a dense retriever, to identify a Pareto-optimal set of images, each contributing complementary aspects of the query. During generation, a multimodal large language model is guided to selectively condition on relevant visual features aligned to specific subqueries for subquery-aware image synthesis. Extensive experiments on MS-COCO, Flickr30K, WikiArt, CUB, and ImageNet-LT demonstrate that Cross-modal RAG significantly outperforms existing baselines in the retrieval and further contributes to generation quality, while maintaining high efficiency.
