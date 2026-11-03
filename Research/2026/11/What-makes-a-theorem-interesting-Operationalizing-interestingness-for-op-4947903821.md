---
title: "What makes a theorem interesting? Operationalizing interestingness for open-ended exploration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02905"
tags: ["定理有趣性", "形式化数学", "评估器建模"]
---

# What makes a theorem interesting? Operationalizing interestingness for open-ended exploration

以数学家挑出的结果为监督建模定理有趣性，发现信号多来自陈述与证明长度等结构特征。

[阅读原文](https://arxiv.org/abs/2611.02905)

## 内容

arXiv:2611.02905v1 Announce Type: new
Abstract: An agent that explores, whether it generates conjectures or research ideas, must decide which of them are worth keeping. This judgment of interestingness is usually delegated to a hand-picked proxy or to a language model, neither of which is known to correspond to what humans actually value. I study it for mathematical theorems, by observing which results mathematicians single out in formal libraries and in papers. I model each way of singling out results as an evaluator that weights features of a result's statement, its proof and dependencies, and split its weights into a shared and a subjective part. In formalized mathematics, ex-ante features predict these selections as well as a large language-model judge, and the two complement each other. Interestingness is also largely shared. One set of weights, carried mostly by structural features such as the length of the statement and of the proof and the subfields the proof draws on, accounts for most of the signal and transfers in part across formal libraries. What remains subjective depends on practices and individual authors more than on subfields. The judge's advantage lies in its knowledge of the canon, and neither the judge nor the features rely on memory of the papers. The approach, which infers what a community finds interesting from what it singles out, can be applied to other sciences.
