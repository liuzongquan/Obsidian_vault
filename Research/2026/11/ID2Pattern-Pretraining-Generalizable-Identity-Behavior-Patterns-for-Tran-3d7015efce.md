---
title: "ID2Pattern: Pretraining Generalizable Identity Behavior Patterns for Transaction Risk Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41988"
tags: ["身份行为模式", "交易风控", "匿名ID分词"]
---

# ID2Pattern: Pretraining Generalizable Identity Behavior Patterns for Transaction Risk Foundation Models

提出ID2Pattern预训练框架，用局部匿名ID分词与多尺度模式码本建模身份行为，工业数据集提升4.13%、公开集提升8.83%。

[阅读原文](https://arxiv.org/abs/2610.41988)

## 内容

arXiv:2610.41988v1 Announce Type: new
Abstract: Large-scale behavioral pretraining offers a promising route to generalizable representations in online payment systems. However, high-cardinality identity fields such as card, device, and account IDs, though rich in behavioral signals, remain underexploited. Their continually growing vocabularies and limited semantic meaning make existing vocabulary-based and semantics-based encodings ill-suited. Their generalizable signal lies not in specific values, but in the identity behavior patterns they exhibit across a transaction sequence. Building on this insight, we propose ID2Pattern, a pretraining framework that brings these patterns into transaction foundation models. ID2Pattern first encodes identity fields with a Local Anonymous ID (LAID) tokenizer, which captures how each identity appears and recurs within the sequence, independent of its specific value. It then pretrains a multi-scale pattern codebook on unlabeled sequences, which abstracts LAID sequences into discrete behavior patterns for downstream prediction. Experiments on an industrial dataset with over 100M sequences and six public datasets show that ID2Pattern consistently outperforms strong baselines, improving industrial by 4.13% and public datasets by 8.83% on average. Notably, ID2Pattern remains equally effective even when all identity values are unseen during training, highlighting its potential to generalize to new users and markets.
