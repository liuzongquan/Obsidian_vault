---
title: "Scalable Tokenization of Transactional Payment Data for Generative AI Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03736"
tags: ["支付数据", "Tokenization", "表格模型"]
---

# Scalable Tokenization of Transactional Payment Data for Generative AI Modeling

提出面向支付交易数据的可扩展分词框架，将高基数类别特征分解为子token。

[阅读原文](https://arxiv.org/abs/2612.03736)

## 内容

arXiv:2612.03736v1 Announce Type: cross
Abstract: The growing interest in Large Tabular Models (LTMs) has driven the adoption of Transformer architectures for tabular data. A key challenge in scaling these models to massive datasets of hundreds billions of rows is tokenization. Traditional approaches that assign one token per unique categorical value fail when high-cardinality features, such as merchant identifiers, exceed millions of distinct values. This in turn leads to vocabulary sizes that are infeasible to train under realistic memory and compute budgets. In this paper, we present a scalable tokenization framework for transformer-based modeling of payment transaction data. The framework decomposes high-cardinality categorical features into fixed-length sub-token sequences drawn from a compact sub-vocabulary, reducing vocabulary size by 40-99% while guaranteeing valid transaction reconstruction during decoding.
