---
title: "Modeling Document and Section Hierarchies in Embedding Space"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21980"
tags: ["hETM", "主题模型", "层级嵌入"]
---

# Modeling Document and Section Hierarchies in Embedding Space

提出层级嵌入主题模型hETM，在嵌入空间用层级先验耦合文档与会话主题分布，并给出摊销变分推断，困惑度与聚类表现优于扁平基线。

[阅读原文](https://arxiv.org/abs/2611.21980)

## 内容

arXiv:2611.21980v1 Announce Type: cross
Abstract: Embedded topic models integrate word embeddings into the topic generation process, producing coherent topics and robust performance on large vocabularies. However, each document is represented by a single topic distribution, ignoring its internal structure. Many real world collections, including legal documents, company and government reports, and online discussion forums, exhibit hierarchical organization in which documents consist of multiple sections that often address distinct subtopics. We introduce the Hierarchical Embedded Topic Model (hETM), a structured topic model that couples the topic distribution of a document and those of its sections through a hierarchical prior in the embedding space. We derive an amortized variational inference procedure for hETM and evaluate it on structured collections from each of these domains. Experimental results show that hETM achieves the lowest or near-lowest held-out perplexity among flat and hierarchical topic model baselines, along with comparable or higher topic quality. It also performs strongly on a downstream clustering task, achieving the best clustering performance on most of the collections.
