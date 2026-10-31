---
title: "Fu-TCM: a multimodal large language model that learns traditional Chinese medicine diagnostic reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38333"
tags: ["Fu-TCM", "中医辨证", "BGPO"]
---

# Fu-TCM: a multimodal large language model that learns traditional Chinese medicine diagnostic reasoning

发布多模态中医LLM Fu-TCM，用BGPO奖励辨证推理，六项基准宏平均准确率81.01%。

[阅读原文](https://arxiv.org/abs/2610.38333)

## 内容

arXiv:2610.38333v1 Announce Type: new
Abstract: Large language models (LLMs) are advancing in multimodal understanding and reasoning, accelerating medical model development. Traditional Chinese medicine (TCM) uses evidence from the four examinations to determine disease location and nature, differentiate syndromes and guide treatment. This diagnostic process constitutes a complete chain of reasoning. We present Fu-TCM, a multimodal TCM LLM trained on data retained after cleaning and filtering an initial collection of approximately 7.12 million examples derived from classical texts, textbooks, medical images, clinical cases and publicly available datasets. The model was further optimized using Bianzheng-Grounded Policy Optimization (BGPO), which explicitly targets syndrome differentiation through rewards for response format, intermediate TCM reasoning fields and final syndrome predictions. Fu-TCM-27B led all six benchmarks spanning TCM reasoning, text and vision, achieving a macro-average accuracy of 81.01% and surpassing the strongest reference model with complete results across all six benchmarks by 7.13 percentage points. Its largest margin was 11.90 points on Fu-bianzheng. Case-level analyses further showed a positive association between intermediate-field accuracy and final syndrome-selection accuracy in most evaluated models. These findings suggest that TCM syndrome differentiation may be computationally learnable and that structured reasoning supervision can improve performance across TCM tasks.
