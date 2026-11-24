---
title: "Explicit Boundary Markers for Subword Vocabularies"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.08847"
tags: ["分词器", "词边界标记", "子词词表"]
---

# Explicit Boundary Markers for Subword Vocabularies

提出用显式词边界标记替代空格约定以减少子词词表重复条目，压缩率基本持平但英俄等语言语言建模bits per byte更低。

[阅读原文](https://arxiv.org/abs/2608.08847)

## 内容

arXiv:2608.08847v3 Announce Type: replace
Abstract: Subword tokenizers represent many common words twice in space-using writing systems, once with a leading space and once without. The two entries have separate embeddings, so occurrences of one word are divided across rows that are trained independently, and the two forms need not even segment the string the same way: " together" may be a single entry while the same word without a preceding space is tokenized as "to" + "gether". Capitalization divides a word further, into as many as six forms. We introduce an alternative to standard whitespace conventions using an explicit word boundary marker, which prevents such duplication. Words are delimited by the boundary markers, and spaces between words are represented as pairs of such markers. Two shift codes do the same for title case and upper case. Switching to this convention mitigates the duplicate-entry issue, but does not improve compression: for both vocabulary-learning algorithms, the best marker scheme stays within one percent of the baseline in characters per token, averaged across six languages. It does result in better language modeling performance for some languages. In English and Russian, language models trained with every marker scheme tested have lower bits per byte than the baseline, suggesting that duplication carries a cost that compression does not capture.
