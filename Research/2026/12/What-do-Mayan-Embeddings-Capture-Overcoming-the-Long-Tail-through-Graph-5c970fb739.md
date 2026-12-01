---
title: "What do Mayan Embeddings Capture? Overcoming the Long-Tail through Graph Topologies and Native Expert Validation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39138"
tags: ["尤卡坦玛雅语", "词嵌入", "Node2Vec"]
---

# What do Mayan Embeddings Capture? Overcoming the Long-Tail through Graph Topologies and Native Expert Validation

构建尤卡坦玛雅语语义相似度专家金标准，发现Node2Vec图嵌入显著优于Word2Vec和FastText，Spearman相关达0.593。

[阅读原文](https://arxiv.org/abs/2611.39138)

## 内容

arXiv:2611.39138v1 Announce Type: cross
Abstract: Word embeddings are essential for modern NLP, yet their development for low-resource languages is hindered by data sparsity and complex morphology. This study addresses the question: What do Mayan embeddings capture? We present the first human-rated gold standard of semantic representations for Yucatec Maya, a morphologically rich language, by introducing a graph-based methodology designed to overcome the long-tail distribution of rare inflected forms. Leveraging a multi-source corpus of 717,471 tokens, we propose an approach using Node2Vec to capture global topological relations, comparing it against traditional local-window baselines. Evaluation was conducted through a rigorous protocol involving five native linguistic experts and a curated gold standard of 90 word pairs. Our results demonstrate that graph-based embeddings significantly outperform distributional methods, achieving a robust Spearman correlation of $\rho = 0.593$ ($p < 10^{-9}$) on the full gold standard, which rises to $\rho = 0.807$ ($p < 10^{-4}$) on high-consensus pairs. In contrast, Word2Vec yields non-significant results ($\rho = 0.170, p > 0.10$), while FastText exhibits non-significant, negative correlations ($\rho = -0.080, p > 0.45$), suggesting that character n-grams introduce morphological noise in small-scale Mayan corpora. Qualitative analysis confirms that graph topologies effectively bridge relational gaps where co-occurrence data is sparse. We release our embeddings, the first expert-validated gold standard, and the processed corpus to support the digital revitalization of the Mayan language family.
