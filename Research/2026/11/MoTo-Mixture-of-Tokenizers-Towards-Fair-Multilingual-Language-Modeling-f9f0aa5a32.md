---
title: "MoTo: Mixture of Tokenizers Towards Fair Multilingual Language Modeling"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11027"
tags: ["MoTo", "多语言分词", "BPE"]
---

# MoTo: Mixture of Tokenizers Towards Fair Multilingual Language Modeling

提出按语言训练BPE并组合为统一词表的MoTo框架，在21种语言中18种提升且保持英语性能。

[阅读原文](https://arxiv.org/abs/2611.11027)

## 内容

arXiv:2611.11027v1 Announce Type: new
Abstract: Large language models rely on a single tokenizer that is chosen at training time and fixed thereafter. Most tokenizers are trained on English-dominant corpora, making them under-serve morphologically rich and non-Latin-script languages, where they can produce fragmented representations, longer sequence lengths, and reduced information density during training. We propose Mixture of Tokenizers MoTo, a modular tokenization framework that trains dedicated per-language BPE tokenizers and composes them into a unified superset vocabulary, where tokens shared across languages are deduplicated into a common ID space. Each tokenizer maintains its own normalization policy, pre-tokenization rules, and vocabulary budget. Despite allocating significantly fewer entries to English, MoTo retains English performance while delivering consistent gains across 18 out of 21 typologically diverse languages spanning six scripts, with improvements most pronounced on morphologically complex and non-Latin-script languages that are systematically underserved by English-dominant tokenizer design. Our results suggest that modular subword tokenization is a practical and extensible alternative to monolithic tokenization for multilingual parity.
