---
title: "Towards English - Mizo Legal Machine Translation: Corpus Creation, Analysis, and Benchmarks"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29943"
tags: ["英语-米佐语", "法律翻译", "语料库"]
---

# Towards English - Mizo Legal Machine Translation: Corpus Creation, Analysis, and Benchmarks

发布首个英语-米佐语印度法院判决平行语料，含13168句，并微调NLLB建立翻译基线。

[阅读原文](https://arxiv.org/abs/2610.29943)

## 内容

arXiv:2610.29943v1 Announce Type: new
Abstract: Indian court proceedings are held in English, so speakers of languages with limited translation technology have limited access to them. We present the first English Mizo parallel dataset of Indian court judgments. It contains 13,168 sentence pairs from the Gauhati High Court and the Supreme Court of India. Professional native Mizo translators translated complete documents; sentence pairs were manually aligned, and two independent reviewers checked the results. Our study finds that English words are borrowed in a very selective way: official and legal terms are almost always kept in English, but words for everyday things like actions, situations, and results are usually expressed in native Mizo. Mizo diacritics are also used inconsistently across the corpus. When we fine tune the NLLB 200 1.3B model on our training data, it scores 27.47 BLEU on a balanced legal test set of 1,000 sentence pairs, an improvement of 7.16 BLEU over the base model. However, it still uses English words about three times more often than a human translator does.
