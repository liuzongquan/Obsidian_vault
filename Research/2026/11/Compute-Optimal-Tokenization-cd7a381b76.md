---
title: "Compute Optimal Tokenization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.01188"
tags: ["分词压缩率", "计算最优", "BLT"]
---

# Compute Optimal Tokenization

训练988个50M-7B模型，发现计算最优下参数量应随字节数而非token数成比例。

[阅读原文](https://arxiv.org/abs/2605.01188)

## 内容

arXiv:2605.01188v3 Announce Type: replace
Abstract: Scaling laws enable the optimal selection of data amount and language model size, yet the impact of the data unit, the token, on this relationship remains underexplored. In this work, we systematically investigate how the information granularity of tokens, controlled by the compression rate (i.e., average bytes of text per token), affects scaling trends. We train 988 latent tokenized models (BLT) ranging from 50M to 7B parameters that enable setting the desired compression rate. This flexibility allows us to study the role of compression rate well beyond 4.57 bytes per token obtained with a popular BPE tokenizer. Our experiments reveal that in compute-optimal configurations, model parameter counts scale proportionally to data size measured in bytes, not in tokens as commonly perceived (Kaplan et al., 2020; Hoffmann et al., 2022). Furthermore, we discover that the optimal compression rate differs from the one obtained with BPE and decreases with compute. These findings generalize to both latent and subword tokenization, as well as to languages other than English, guiding language model developers on tokenization scheme selection for maximal compute efficiency.
