---
title: "Prompting Is All You Need: Multi-view Prompting Large Language Models for Aspect-Based Sentiment Analysis"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 71
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.28058"
tags: ["LLM-MvP", "多视图提示", "ABSA"]
---

# Prompting Is All You Need: Multi-view Prompting Large Language Models for Aspect-Based Sentiment Analysis

提出LLM-MvP多视图提示，结合模式约束解码与前缀缓存，缩小少样本提示与微调模型差距。

[阅读原文](https://arxiv.org/abs/2605.28058)

## 内容

arXiv:2605.28058v2 Announce Type: replace
Abstract: Recent work explored the capabilities of Large Language Models (LLMs) in Aspect-Based Sentiment Analysis (ABSA) through few-shot prompting, requiring substantially fewer annotated examples while achieving notable improvements over zero-shot baselines. However, a performance gap remained compared to models fine-tuned on about a thousand examples, and the computational costs of LLM inference present practical barriers to deployment. We introduce LLM-based Multi-view Prompting (LLM-MvP), which adapts the multi-view principle of considering multiple element orderings to LLM prompting. By combining schema-constrained decoding with prefix caching, LLM-MvP substantially reduces the computational overhead of processing multiple views. Experiments on five benchmark datasets show that LLM-MvP narrows the gap between few-shot prompting and fine-tuned models, surpassing fine-tuned T5-based models in several settings.
