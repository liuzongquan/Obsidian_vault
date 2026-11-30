---
title: "Beyond the Vocabulary: Interpreting Visual Tokens in Large-Scale Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36461"
tags: ["ICA", "视觉Token", "LVLM可解释性"]
---

# Beyond the Vocabulary: Interpreting Visual Tokens in Large-Scale Vision-Language Models

用独立成分分析在词表空间外分析LVLM各层视觉Token，发现物体类别、位置和颜色相关轴。

[阅读原文](https://arxiv.org/abs/2611.36461)

## 内容

arXiv:2611.36461v1 Announce Type: new
Abstract: Large-scale vision-language models (LVLMs) process visual and textual tokens through the shared Transformer layers that generate language, yet it remains unclear what visual information is represented inside the language model (LM) component and how these representations interact across layers. Prior work often interprets visual tokens through language-centric tools such as the logit lens, which decode visual representations as text tokens, whereas non-linguistic structure, such as token position, can be difficult to characterize in vocabulary space. We introduce an Independent Component Analysis (ICA)-based framework for analyzing visual token representations across LM layers without projecting them into vocabulary space. Our analyses across different LVLM architectures reveal ICA axes associated with object categories, token positions, and, qualitatively, color, with systematic, model-dependent layerwise variation in the prevalence of object- and position-selective axes. These results show that the organization of visual-token representations along interpretable semantic and spatial axes changes across LM layers, highlighting ICA as a complementary lens for analyzing visual tokens beyond vocabulary-space projections.
