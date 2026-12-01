---
title: "Matched-null testing of word embedding geometry"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40144"
tags: ["词嵌入几何", "匹配零假设", "内在维度"]
---

# Matched-null testing of word embedding geometry

提出匹配零假设检验词嵌入几何，发现GloVe与Word2Vec内在维度显著低于其零假设。

[阅读原文](https://arxiv.org/abs/2611.40144)

## 内容

arXiv:2611.40144v1 Announce Type: cross
Abstract: This paper represents an on-going statistical investigation into the properties and shape of semantic space, in which we probe for structure in embeddings. On Gaussian samples with a word embedding's covariance, statistics of intrinsic dimension, curvature, and hyperbolicity take values that would count as evidence of structure in an embedding; we argue that an embedding's value supports a structural claim only when it departs from the statistic's distribution over these samples, the covariance-matched null. Crediting the structure to the training corpus requires a second comparison, against embeddings retrained on shuffled text. Matched-null testing reports each difference in standard deviations of its null. On the unit sphere, with 2000-word samples and 20 neighbors, the Levina--Bickel estimator gives 26 to 27 for GloVe and Word2Vec, against 61 to 71 for their nulls, which span the full space. Skip-gram and GloVe trained on a Wikipedia slice show a similar deficit, and retrained on shuffled copies they retain at most 13% of it. Since shuffling keeps each word's frequency and randomizes its contexts, the deficit depends mostly on co-occurrence. Every model trained on intact text exceeds its null in mean Ollivier--Ricci curvature, yet skip-gram retrained on shuffled text reproduces 91% of that excess through hubs. On intact text, skip-gram's graph has few hubs, so the source of its excess is undetermined. Khrulkov and colleagues read a low ratio of Gromov $\delta$ to diameter as evidence that data suit hyperbolic embeddings. On the sphere, the ratio is within two standard deviations of its null mean.
