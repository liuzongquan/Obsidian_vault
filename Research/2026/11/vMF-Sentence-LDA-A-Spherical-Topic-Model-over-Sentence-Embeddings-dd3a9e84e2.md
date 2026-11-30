---
title: "vMF Sentence LDA: A Spherical Topic Model over Sentence Embeddings"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 68
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.05095"
tags: ["vMF", "主题模型", "句子嵌入"]
---

# vMF Sentence LDA: A Spherical Topic Model over Sentence Embeddings

提出vMF Sentence LDA，用冯·米塞斯分布建模句向量主题，参数与迭代成本随维度线性增长。

[阅读原文](https://arxiv.org/abs/2610.05095)

## 内容

arXiv:2610.05095v2 Announce Type: replace
Abstract: Latent Dirichlet Allocation (LDA) and models derived from it remain widely used topic models. LDA observes each document as a bag-of-words and models each topic by a categorical distribution over the vocabulary, so that it uses neither the internal structure of the document nor the similarity in meaning between words. Earlier work has responded to this limitation in two ways: many models have introduced embeddings, and some have assigned topics to sentences rather than to words. Their combination, a topic model that observes sentence embeddings, remains little explored. We propose vMF Sentence LDA (vSLDA), which keeps the admixture structure of LDA, observes each sentence as its L2-normalized embedding and models each topic by a von Mises-Fisher (vMF) distribution, which matches the cosine geometry of sentence embeddings. Its per-topic parameter count and per-iteration cost are linear in the embedding dimension, versus quadratic for the full-covariance Gaussian distribution in the existing model over sentence embeddings. We evaluate vSLDA where the limitation is expected to matter most, among topics that share much of their vocabulary: the topics that subdivide the one subject of a collection, and the narrow topics that result when a corpus is divided into a large number of topics. On two corpora, vSLDA attains the best mean rank against eight baselines when the fine categories within each coarse category are classified from the document-topic distributions. On the whole corpus, its advantage appears or widens as the number of topics grows. Weighting the word frequencies of each sentence by its topic posterior yields expected topic-word counts of the same form as those of LDA, so that the standard topic coherence and diversity measures apply to models that assign topics to sentences. On their product, topic quality, vSLDA leads in most within-category conditions of both corpora.
