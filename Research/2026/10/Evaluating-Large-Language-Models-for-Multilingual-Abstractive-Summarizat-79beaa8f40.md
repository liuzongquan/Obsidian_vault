---
title: "Evaluating Large Language Models for Multilingual Abstractive Summarization: A Comprehensive Study of English and Bengali"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19003"
tags: ["多语言摘要", "Bengali", "LLM评测基准"]
---

# Evaluating Large Language Models for Multilingual Abstractive Summarization: A Comprehensive Study of English and Bengali

构建英语与孟加拉语XL-Sum零样本摘要基准，评测八个LLM，发现英语表现强不必然迁移到孟加拉语，不同指标给出不同排名。

[阅读原文](https://arxiv.org/abs/2610.19003)

## 内容

arXiv:2610.19003v1 Announce Type: new
Abstract: Abstractive summarization remains challenging across languages, where linguistic quality and factual consistency may diverge, particularly in low-resource settings. We present a standardized zero-shot benchmark of eight closed-source and open-weight LLMs on size-matched English and Bengali XL-Sum test sets. Our evaluation combines lexical and semantic metrics with reference-free factuality verification and multidimensional LLM-as-a-Judge assessment, providing a comprehensive analysis of both surface-level quality and factual reliability in multilingual summarization. Results reveal substantial cross-lingual variation: GPT-5.6 Luna leads several English lexical metrics but does not maintain the same advantage in Bengali, where LLaMA 3.3 70B achieves the highest ROUGE and BLEU scores. Gemini 2.5 Flash obtains the highest observed Bengali factuality score. Furthermore, evaluation methods produce different model rankings, highlighting the limitations of relying on a single metric for multilingual summarization assessment. These findings demonstrate that strong English summarization performance does not necessarily transfer to Bengali and emphasize the need for comprehensive evaluation frameworks for low-resource languages.
