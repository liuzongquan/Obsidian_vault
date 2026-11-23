---
title: "Enhancing Attention with Higher-Order Attention"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27764"
tags: ["高阶注意力", "互信息分解", "对比解码"]
---

# Enhancing Attention with Higher-Order Attention

提出基于条件互信息分解与高阶相关性的注意力变体，增强自回归概率信息量。

[阅读原文](https://arxiv.org/abs/2611.27764)

## 内容

arXiv:2611.27764v1 Announce Type: new
Abstract: Current decoder large language models rely on a combination of attention, feed forward and residual layers. The attention used is autoregressive (AR) though this is not strictly correct, as we note. That motivates the introduction of other attention methods that, while also not strictly AR, do enhance the AR character. One is based on a decomposition of mutual information (MI) into a set of Conditional MIs (CMIs) that correlate key tokens with pairs of query tokens. A second, higher-order attention, introduces correlations between contiguous key and query tokens. A third introduces correlations between a set of key and query tokens and uses a Generalized Maximum Entropy Principle to obtain an attention expression spanning a sequence of tokens. All these methods may enhance the information content of the autoregressive probabilities that are used in inference/generation. Applications to contrastive decoding and a systematic analysis of autoregressive probabilities are presented.
