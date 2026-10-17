---
title: "Encoded but Exposed: Language Embeddings can Reveal More Than They Should in Recommender Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21713"
tags: ["语言嵌入", "隐私泄露", "推荐系统"]
---

# Encoded but Exposed: Language Embeddings can Reveal More Than They Should in Recommender Systems

证明推荐系统中物品语言嵌入可被余弦相似度攻击高排名还原身份，并可传播到用户重识别，混淆描述存在效用权衡。

[阅读原文](https://arxiv.org/abs/2610.21713)

## 内容

arXiv:2610.21713v1 Announce Type: cross
Abstract: Language embeddings are increasingly used in recommenders to represent item content, but their privacy risks remain poorly understood. We study whether item embeddings can reveal item identities when an adversary has access to auxiliary item text from external sources. We show that a simple cosine-similarity attack can recover item identities with high mean reciprocal rank across language models and candidate-set settings on two real-world datasets. Leakage is strongest when the adversary's partial information overlaps with the victim representation, but it also persists through semantic alignment between independently sourced descriptions. We further show that item leakage can propagate to user re-identification from sparse ratings. Finally, we evaluate obfuscated descriptions as a mitigation and find a clear leakage-utility tradeoff.
