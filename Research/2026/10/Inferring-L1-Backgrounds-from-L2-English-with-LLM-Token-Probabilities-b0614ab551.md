---
title: "Inferring L1 Backgrounds from L2 English with LLM Token Probabilities"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 68
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23309"
tags: ["母语识别", "token概率", "L2英语"]
---

# Inferring L1 Backgrounds from L2 English with LLM Token Probabilities

论文用Llama 3.1 token概率推断二语英语作者母语背景，70B在三数据集达SOTA。

[阅读原文](https://arxiv.org/abs/2610.23309)

## 内容

arXiv:2610.23309v1 Announce Type: new
Abstract: Native language identification (NLI) infers a non-native speaker's first language (L1) from their second language (L2) production. We investigate a token probability approach that scores each text sample as a continuation of a prompt prefix specifying a candidate L1, then predicts the candidate with the highest score. We evaluate our approach using Llama 3.1 8B and 70B on three datasets: TOEFL9, Write and Improve 2024, and BULATS-L1. We compare its performance with previous prompting-based classification approaches. Token-probability scoring substantially improves on direct classification, particularly with the 8B model, while the 70B model achieves state-of-the-art performance across all datasets. Our results indicate that pretrained LLMs' token probabilities contain information useful for distinguishing L1 backgrounds from L2 English production.
