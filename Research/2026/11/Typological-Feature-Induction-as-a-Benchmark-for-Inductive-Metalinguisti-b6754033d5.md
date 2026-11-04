---
title: "Typological Feature Induction as a Benchmark for Inductive Metalinguistic Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04421"
tags: ["类型学特征归纳", "元语言推理", "基准"]
---

# Typological Feature Induction as a Benchmark for Inductive Metalinguistic Reasoning

提出从16个句对推断未知语言类型学特征的任务，发现LLM主要依赖语言先验而非推理，揭示基准缺陷。

[阅读原文](https://arxiv.org/abs/2611.04421)

## 内容

arXiv:2611.04421v1 Announce Type: new
Abstract: Existing metalinguistic reasoning benchmarks require both inference of rules and their application, making failures hard to diagnose. We introduce typological feature induction (TFI) which targets the former step. Given sentences in an unnamed language paired with translations in a known pivot language, models must predict a typological feature of the unnamed language. From Grambank and multi-parallel corpora, we automatically build evaluation questions over 195 languages. We find that LLMs identify 59--80% of these languages from only 16 sentence pairs; and misaligning the translations barely affects their accuracy, suggesting reliance on prior knowledge of the language. Enciphering text to prevent recognition increases the corpus' utility, but mainly for features where target and pivot languages agree. On languages which models cannot identify, neither open model outperforms a majority-value baseline. Since induction from raw text aligns with field linguists' use-case, this work indicates the models tested are not yet ready for this role. TFI offers a scalable path to track progress in this direction.
