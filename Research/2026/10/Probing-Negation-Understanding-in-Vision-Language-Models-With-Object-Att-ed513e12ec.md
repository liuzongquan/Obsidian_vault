---
title: "Probing Negation Understanding in Vision-Language Models With Object Attention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20852"
tags: ["否定理解", "视觉语言模型", "注意力分析"]
---

# Probing Negation Understanding in Vision-Language Models With Object Attention

分析视觉语言模型处理否定时的注意力模式，发现其不像人类那样转移注意且依赖注意力外机制。

[阅读原文](https://arxiv.org/abs/2610.20852)

## 内容

arXiv:2610.20852v1 Announce Type: cross
Abstract: Negation is a fundamental aspect of language understanding and it is important vision-language models (VLMs) are able to process it effectively. We investigate how VLMs process negation by analysing attention patterns of different models. We draw comparisons between human gaze and attention in models when processing affirmative vs negated statements. We compare object level model attention to human eye-fixations in both binary and multary settings, evaluating with both synthetic and realistic datasets. We find models generally do not follow human-like attention patterns when resolving negation, suggesting they rely on mechanisms outside of attention. While layerwise analysis shows that PaliGemma2-3B shifts object attention to the alternative under negation, our headwise ablations suggest this is a byproduct rather than a negation processing mechanism. Additionally, we find that LLaVA-1.5-7B displays a spatial bias towards left-side objects. Our evaluation of models on downstream tasks shows that all models have a discrepancy between affirmative and negated questions highlighting the need to better understand the underlying processing of negation to close this performance gap. Code available at https://github.com/otmive/negation\_attention
