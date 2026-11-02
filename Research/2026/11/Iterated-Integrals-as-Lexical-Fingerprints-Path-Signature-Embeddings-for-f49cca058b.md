---
title: "Iterated Integrals as Lexical Fingerprints: Path Signature Embeddings for Lexical Similarity"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41855"
tags: ["路径签名", "词汇相似度", "Word2Vec"]
---

# Iterated Integrals as Lexical Fingerprints: Path Signature Embeddings for Lexical Similarity

用Word2Vec轨迹的路径签名构造句向量，深度2签名最佳平衡字符与词级相似度，并保留词序信息。

[阅读原文](https://arxiv.org/abs/2610.41855)

## 内容

arXiv:2610.41855v1 Announce Type: new
Abstract: While sentence embeddings are primarily designed for semantic generalization, their latent geometry implicitly encodes surface-level lexical properties, a relationship that remains poorly understood. Shallow pooling methods discard word order, while deep Transformer models obscure these lexical alignments behind computational complexity and uninterpretable spaces. We propose constructing sentence embeddings via the path signature of Word2Vec trajectories, leveraging the iterated integrals of rough path theory to create representations that explicitly capture sequential and lexical structure in a geometrically tractable manner. Through extensive ablations spanning Word2Vec dimensions, signature depths, and PCA compression, we correlate embedding distances against five lexical string metrics: Levenshtein, Jaro-Winkler, word Jaccard, phoneme Levenshtein, and character TF-IDF. We reveal that while average pooling almost entirely fails to capture character-level edit distances, path signatures strongly align with them, with depth 2 signatures optimally balancing character and word-level sensitivities. Furthermore, we demonstrate that the critical lexical variance is concentrated in a highly compact PCA subspace, and unlike pooling, signatures structurally preserve and quantify word order. These findings establish path signatures not as semantic generalizers, but as rigorous mathematical lenses that explicitly encode discrete lexical structures and word order, offering an interpretable alternative to opaque deep learning for lexical tracking.
