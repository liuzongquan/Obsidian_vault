---
title: "Patch-Level Tokenization with CNN Encoders and Attention for Improved Transformer Time-Series Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.12467"
tags: ["Patch分词", "时间序列", "CNN编码器"]
---

# Patch-Level Tokenization with CNN Encoders and Attention for Improved Transformer Time-Series Forecasting

提出两阶段时间序列预测框架，用CNN提取patch级token并结合注意力建模全局依赖。

[阅读原文](https://arxiv.org/abs/2601.12467)

## 内容

arXiv:2601.12467v4 Announce Type: replace-cross
Abstract: Transformer-based models have shown strong performance in time-series forecasting by leveraging self-attention to model long-range temporal dependencies. However, their effectiveness depends critically on the quality and structure of input representations derived from raw multivariate time-series data, particularly as sequence length and data scale increase. This paper proposes a two-stage forecasting framework that explicitly separates local temporal representation learning from global dependency modelling. In the proposed approach, a convolutional neural network operates on fixed-length temporal patches to extract short-range temporal dynamics and non-linear feature interactions, producing compact patch-level token embeddings. Token-level self-attention is applied during representation learning to refine these embeddings, after which a Transformer encoder models inter-patch temporal dependencies to generate forecasts. The method is evaluated on a synthetic multivariate time-series dataset with controlled static and dynamic factors, using an extended sequence length and a larger number of samples. Experimental results demonstrate that the proposed framework consistently outperforms a convolutional baseline under increased temporal context and remains competitive with a strong patch-based Transformer model. These findings indicate that structured patch-level tokenization provides a scalable and effective representation for multivariate time-series forecasting, particularly when longer input sequences are considered.
