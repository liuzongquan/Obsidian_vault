---
title: "CETaD: Contradiction Extraction from Textual Data using Siamese Network Embeddings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05348"
tags: ["CETaD", "矛盾抽取", "孪生网络"]
---

# CETaD: Contradiction Extraction from Textual Data using Siamese Network Embeddings

提出CETaD用孪生网络嵌入与代表点比较从大规模语料抽取矛盾句对，检索对矛盾概率超85%。

[阅读原文](https://arxiv.org/abs/2612.05348)

## 内容

arXiv:2612.05348v1 Announce Type: cross
Abstract: Contradiction extraction from textual data has important applications in fake news detection, rumor identification in social media, and verification of factual claims in scientific texts. Although contradiction detection between two sentences has been studied as a subfield of Natural Language Inference (NLI), and various models have been developed, applying these models to extract contradictory sentence pairs from large text corpora remains unexplored. In this paper, we propose CETaD, a method which first trains a siamese network on NLI datasets. Secondly, the trained Siamese network is used to embed the sentences of the target corpus. Finally, by selecting a set of representative points in the embedding space and comparing sentence embeddings with these representative points, contradictory sentence pairs are efficiently extracted. Numerical results show that the pairs retrieved by CETaD are contradictory with a probability of over 85%. Furthermore, a more rigorous evaluation of CETaD was conducted by constructing a dedicated corpus using fact-checking datasets. To assess its performance in real-world applications, CETaD was applied to abstracts of medical research papers from PubMed. In addition to extracting contradictory sentence pairs in this domain, the retrieved sentences were further evaluated using a large language model.
