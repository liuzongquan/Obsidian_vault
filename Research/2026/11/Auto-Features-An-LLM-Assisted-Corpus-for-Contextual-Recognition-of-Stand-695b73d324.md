---
title: "Auto-Features: An LLM-Assisted Corpus for Contextual Recognition of Standard and Optional Car Features"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33974"
tags: ["Auto-Features", "命名实体识别", "汽车配置"]
---

# Auto-Features: An LLM-Assisted Corpus for Contextual Recognition of Standard and Optional Car Features

构建Auto-Features语料，将汽车配置识别建模为特征条件命名实体识别，含430条人工金标与925条LLM银标广告。

[阅读原文](https://arxiv.org/abs/2611.33974)

## 内容

arXiv:2611.33974v1 Announce Type: new
Abstract: We present Auto-Features, a corpus for detecting a car's standard and optional features in advertisement text, given the feature catalogue of that exact vehicle. Sellers name the same feature in many ways. We therefore cast the task as feature-conditioned, or contextual, named entity recognition: extract the span that expresses one given catalogue feature. An entity-linking view follows from the same output. The corpus has a human-gold layer (430 adverts) from screened annotators and an LLM-silver layer (925 adverts) auto-annotated by a search-grounded LLM. We also contribute the way it was built. Every LLM output is validated, and each kind of failure has its own remedy. Malformed output is patched. Hallucinated content triggers a fresh attempt by a stronger model. Links to features outside the candidate list are dropped and counted (3 in 10,928 records). The LLM annotates alone only after its agreement with human annotators on link verification is comparable to human-human agreement. On advert-disjoint splits, a LoRA-tuned 4B LLM reaches 63.9% span F1 and 76.1% on the entity-linking view. A fine-tuned encoder reaches 59.0% and 74.1%. The margin is widest on catalogue features never seen in training (54.5% vs. 49.0%).
