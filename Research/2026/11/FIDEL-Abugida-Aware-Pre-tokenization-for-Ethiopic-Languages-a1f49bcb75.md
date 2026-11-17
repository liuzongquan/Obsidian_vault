---
title: "FIDEL: Abugida-Aware Pre-tokenization for Ethiopic Languages"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20216"
tags: ["FIDEL", "埃塞俄比亚语", "预分词"]
---

# FIDEL: Abugida-Aware Pre-tokenization for Ethiopic Languages

论文提出FIDEL阿布吉达感知预分词，在三种埃塞俄比亚语上固定条件评测，新闻分类一致提升。

[阅读原文](https://arxiv.org/abs/2611.20216)

## 内容

arXiv:2611.20216v1 Announce Type: new
Abstract: Subword tokenizers assume that meaningful linguistic units can be recovered by splitting text at learned boundaries, an assumption better suited to concatenative morphology than to Semitic root-and-pattern systems. The challenge is acute for the Ethiopic languages, whose abugida script encodes consonant-vowel units as single characters and hides consonantal structure. We introduce FIDEL (FId\"al DEcomposition and Linearization), a family of reversible abugida-aware pre-tokenization schemes that expose consonant and vowel-order structure, extend SPLINTER reductions from abjad scripts to the Ethiopic abugida, and evaluate them on three Ethiopic languages under controlled conditions, holding corpus, architecture, budget and protocol fixed so that tokenization is the only variable. We report intrinsic tokenizer statistics for BPE and UnigramLM across vocabulary sizes alongside downstream NLP tasks, including transfer scenarios. We find that FIDEL reduction improves news classification consistently and named-entity recognition at larger capacity, while sentiment analysis performance declines under the more aggressive schemes, and extractive question answering performance is preserved.
