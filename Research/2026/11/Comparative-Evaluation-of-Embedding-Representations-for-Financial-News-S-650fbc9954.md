---
title: "Comparative Evaluation of Embedding Representations for Financial News Sentiment Analysis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.13749"
tags: ["金融情绪分析", "嵌入表示", "小样本"]
---

# Comparative Evaluation of Embedding Representations for Financial News Sentiment Analysis

对比Word2Vec、GloVe与句向量在349条金融新闻上的情绪分类，小数据下预训练嵌入收益递减。

[阅读原文](https://arxiv.org/abs/2512.13749)

## 内容

arXiv:2512.13749v3 Announce Type: replace-cross
Abstract: Financial sentiment analysis enhances market understanding. However, standard Natural Language Processing (NLP) approaches encounter significant challenges when applied to small datasets. This study presents a comparative evaluation of embedding-based techniques for financial news sentiment classification in resource-constrained environments. Word2Vec, GloVe, and sentence transformer representations are evaluated in combination with gradient boosting on a manually labeled dataset of 349 financial news headlines. Experimental results identify a substantial gap between validation and test performance. Despite strong validation metrics, models underperform relative to trivial baselines. The analysis indicates that pretrained embeddings yield diminishing returns below a critical data sufficiency threshold. Small validation sets contribute to overfitting during model selection. Practical application is illustrated through weekly sentiment aggregation and narrative summarization for market monitoring. Overall, the findings indicate that embedding quality alone cannot address fundamental data scarcity in sentiment classification. Practitioners with limited labeled data should consider alternative strategies, including few-shot learning, data augmentation, or lexicon-enhanced hybrid methods.
