---
title: "The Token Tax: Systematic Bias in Multilingual Tokenization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.05486"
tags: ["Token Tax", "多语言分词", "AfriMMLU"]
---

# The Token Tax: Systematic Bias in Multilingual Tokenization

在AfriMMLU上评测11个LLM，发现token生育率越高准确率越低，并提出形态学感知分词建议。

[阅读原文](https://arxiv.org/abs/2509.05486)

## 内容

arXiv:2509.05486v2 Announce Type: replace-cross
Abstract: Tokenization inefficiency is associated with structural disadvantages for morphologically complex, low-resource languages, inflating compute resources and reducing accuracy. We evaluate 11 large language models (LLMs) on AfriMMLU (5 subjects; 16 African languages); for the 10 models whose fertility we could compute, higher token fertility is associated with lower accuracy: all 50 model--subject slopes are negative, 24 are significant at p<0.05, and 12 remain significant after false-discovery-rate correction. We further find that reasoning models (e.g., DeepSeek R1, o1) have the highest average accuracy and the smallest English-African gaps among the models evaluated. In terms of economics, a doubling in tokens results in quadrupled training cost and time, underscoring the "token tax" faced by many languages. These results motivate morphologically aware tokenization, fair pricing, and multilingual benchmarks for equitable natural language processing (NLP).
