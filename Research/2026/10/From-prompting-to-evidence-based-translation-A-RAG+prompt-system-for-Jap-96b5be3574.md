---
title: "From prompting to evidence-based translation: A RAG+prompt system for Japanese-Chinese translation and its pedagogical potential"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.03387"
tags: ["RAG", "日中翻译", "NMCC"]
---

# From prompting to evidence-based translation: A RAG+prompt system for Japanese-Chinese translation and its pedagogical potential

构建RAG+Prompt日中翻译系统，在含名词修饰从句的句子上BLEU由24.28提升至29.96。

[阅读原文](https://arxiv.org/abs/2605.03387)

## 内容

arXiv:2605.03387v2 Announce Type: replace
Abstract: Large language models perform well on high-resource pairs but are less reliable for Japanese-Chinese sentences containing noun-modifying clause constructions (NMCCs). This study evaluates a retrieval-augmented generation RAG+Prompt translation system that integrates linguistic analysis, embedding-based retrieval, prompt construction, and LLM generation without modifying the base model. The analysis module outputs A1 (inner vs. outer NMCC) and A2 (risk predictions: lexical choice/NMCC handling/word order/style/register); top-k = 5 similar Ja-Zh examples (L2 distance) and A1/A2 are inserted into an enhanced prompt. Using GPT-4o and a 66-sentence test set, we compare six knowledge-base sizes (0/100/200/500/1,000/2,000). Macro-averaged sentence-level BLEU (1-4-gram with brevity penalty; cased; Chinese at the character level) is the sole metric. Mean BLEU increases from 24.28 at 0 (RAG disabled) to 29.96 at 2,000 (+5.68; +23.4%). The upward trend holds across sizes, with larger knowledge bases yielding higher scores. We conclude that the RAG+Prompt translation system improves Ja-Zh translation of sentences containing NMCCs in an interpretable and auditable manner. Limitations include one base model, one metric, and reliance on published texts and commercial APIs; future work will broaden genres, language pairs, and evaluation metrics.
