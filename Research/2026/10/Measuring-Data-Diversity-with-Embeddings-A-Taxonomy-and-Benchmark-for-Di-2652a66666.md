---
title: "Measuring Data Diversity with Embeddings: A Taxonomy and Benchmark for Diversity Measures"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24888"
tags: ["EmbDivBench", "数据多样性", "Graph Entropy"]
---

# Measuring Data Diversity with Embeddings: A Taxonomy and Benchmark for Diversity Measures

提出21种嵌入多样性度量分类和EmbDivBench基准，发现Graph Entropy整体优于常用平均成对距离。

[阅读原文](https://arxiv.org/abs/2610.24888)

## 内容

arXiv:2610.24888v1 Announce Type: new
Abstract: Diversity is a critical property of text corpora, with direct implications for training data curation, test set design, and model generalization. However, its measurement remains fragmented and poorly understood. Existing embedding-based diversity measures vary widely in how they are computed and can yield substantially different diversity scores on the same data, yet no systematic comparison of their empirical behaviour exists. We make two contributions toward addressing this gap. First, we present a taxonomy of 21 embedding-based diversity measures, organizing them into four families based on their underlying computations. Second, we introduce EmbDivBench, a benchmark that evaluates these measures along three conceptually distinct components (variety, balance and disparity) on both simulated and natural text data. Although Mean Pairwise Distance is the most commonly used measure, our experiments show that it is outperformed by several alternatives on the three diversity components, with Graph Entropy being the best choice overall. Lastly, we distil these findings into practical recommendations for diversity measure selection.
