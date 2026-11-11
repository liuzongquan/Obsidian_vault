---
title: "When does text encoding matter for language modeling?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14459"
tags: ["UTF-8", "Aether编码", "字节级模型"]
---

# When does text encoding matter for language modeling?

比较多种文本编码在字节级语言模型上的表现，发现信息密度高的文字受益，提出Aether混合方案。

[阅读原文](https://arxiv.org/abs/2611.14459)

## 内容

arXiv:2611.14459v1 Announce Type: new
Abstract: UTF-8's role as the de facto encoding standard in language models introduces cross-lingual inequities due to its variable-length design. However, the effect that this encoding choice has on model performance remains largely unexamined. In this work, we investigate how text encoding impacts the performance of byte-level language models, comparing UTF-8 with a wide range of other encoding strategies, including other Unicode-based approaches, language-specific encodings, and our own customized encodings. To facilitate our analysis, we propose Aether: a hybrid encoding scheme that uses script-specific encodings for our target setting while maintaining full Unicode coverage through UTF-8 fallbacks, using this framework to model four orthographically diverse languages. Surprisingly, we find that while languages with information-dense characters (Chinese, Korean) significantly benefit from compressive encodings, languages whose characters carry less information individually (Georgian, Tamil) are largely insensitive to encoding choice. In light of these findings, we argue that text encoding should be a language-specific design decision, rather than a universal default.
