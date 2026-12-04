---
title: "Which State Should Prediction Read? A Mechanistic Analysis of State-Prediction Separation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36917"
tags: ["状态预测分离", "Sequential", "Transformer架构"]
---

# Which State Should Prediction Read? A Mechanistic Analysis of State-Prediction Separation

把隐状态存储与下一token预测拆为两塔，发现预测依赖后期状态层，Sequential在四个规模胜出。

[阅读原文](https://arxiv.org/abs/2611.36917)

## 内容

arXiv:2611.36917v2 Announce Type: replace-cross
Abstract: Each hidden state in a decoder-only Transformer does two jobs: it stores context for later tokens and predicts the next token. To study each job separately, we split them into two towers with separate weights. Attention patterns show a division of labor: state heads record each position's previous token, and prediction heads match against that record. Ablating those state heads hurts retrieval more than other predictions, and restoring one head after corrupting the context recovers part of the lost signal. Linear probes show that state keeps previous-token information through its final layer, while prediction drops it in later layers as it builds the next-token distribution. Restricting prediction's reads and lesioning layers show that prediction depends most on later state layers and distant positions. We therefore design Sequential, in which every prediction layer reads the final state. At equal non-embedding parameters and FLOPs, Sequential beats the Transformer at all four sizes we test (up to 327M non-embedding parameters), cutting validation loss by 0.042-0.079 nats/token and raising zero-shot accuracy. It also leads on out-of-domain text at 92M and 327M and holds its loss lead across 32K-token documents at 92M. Against State-Prediction Separation (SPS), which uses nearly twice the FLOPs per token, Sequential matches or beats it per token at small sizes and beats it at equal training FLOPs.
