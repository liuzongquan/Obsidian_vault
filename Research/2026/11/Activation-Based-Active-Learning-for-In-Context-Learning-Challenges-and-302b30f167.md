---
title: "Activation-Based Active Learning for In-Context Learning: Challenges and Insights"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.05134"
tags: ["主动学习", "上下文学习", "负结果"]
---

# Activation-Based Active Learning for In-Context Learning: Challenges and Insights

测试基于MLP激活的深度主动学习用于上下文示例选择，得到相关性不超0.33的负结果。

[阅读原文](https://arxiv.org/abs/2606.05134)

## 内容

arXiv:2606.05134v3 Announce Type: replace
Abstract: Deep active learning has previously been explored for LLM in-context sample selection, but not with methods that utilise recent advances in understanding of transformer activations. In this paper, we test the hypothesis that model activations could provide a fine-grained signal to optimise the selection of in-context examples. We present a comprehensive analysis of MLP activation-based deep active learning methods applied to in-context learning, including how different attention masking strategies impact active learning across diverse classification and generative datasets, using both Llama-3.2-3B and Qwen2.5-3B base models. However, we find a negative result: MLP and embedding layer outputs, viewed through the lenses of massive activations or the first four moments, do not correlate with example quality or task performance. Specifically, the absolute Spearman correlation coefficient is at most 0.33 for all tasks and models we tested, showing that such activation-based sampling should not be used for in-context learning. We hypothesise that this may be due to superposition, whereby models represent more features than they have dimensionality, suggesting that methods like Sparse Autoencoders (SAEs) may be a promising future direction.
