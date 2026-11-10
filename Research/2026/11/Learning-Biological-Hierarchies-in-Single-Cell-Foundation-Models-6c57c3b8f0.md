---
title: "Learning Biological Hierarchies in Single-Cell Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10838"
tags: ["scOntoFM", "细胞本体", "单细胞基座"]
---

# Learning Biological Hierarchies in Single-Cell Foundation Models

提出scOntoFM，将细胞本体层级嵌入表征学习，零样本场景提升明显。

[阅读原文](https://arxiv.org/abs/2611.10838)

## 内容

arXiv:2611.10838v1 Announce Type: cross
Abstract: Cell types are organized by taxonomic relationships that define lineages in the so-called cell ontology. However, most existing foundation models typically ignore cell-type lineages encoded in this cell ontology. We introduce a biologically informed foundation model called scOntoFM, which embeds hierarchical cell ontology into representation learning. Using Lowest Common Ancestor (LCA) distances from the ontology graph, our framework pairs efficient offline triplet sampling with hierarchical cell-ontology learning. This approach jointly preserves local neighborhoods and shapes the global embedding geometry to reflect the ontology structure. Across diverse cell- and gene-level benchmarks, the model consistently improves performance, with especially strong gains in zero-shot settings. Our model also balances batch integration with biological structure preservation, providing complementary perspectives to existing embedding evaluation frameworks and supporting scalable biological discovery.
