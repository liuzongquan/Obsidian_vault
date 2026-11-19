---
title: "Dreaming Up Authors: Factual Prevalence and LLM Hallucinations in Academic Authorship Attribution"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23530"
tags: ["LLM幻觉", "作者归属", "引用量"]
---

# Dreaming Up Authors: Factual Prevalence and LLM Hallucinations in Academic Authorship Attribution

以引用量为事实流行度代理，发现LLM在低引用论文作者归属上幻觉率超98%，高引用低于37%，主因检索受限。

[阅读原文](https://arxiv.org/abs/2611.23530)

## 内容

arXiv:2611.23530v1 Announce Type: new
Abstract: Large Language Models (LLMs) are widely used for question answering but are prone to hallucinations, yet the underlying causes, particularly the role of factual prevalence in training data, remain underexplored. In this work, we study this through academic authorship attribution, hypothesizing that hallucinations are more likely for less prevalent papers. Using citation count as a proxy for factual prevalence, we curate a dataset of 1.92 million papers across eight scientific disciplines with stratified samples by citation level. Experiments on three state-of-the-art LLMs confirm our hypothesis, revealing a robust inverse relationship between hallucination rate and citation count across all models and disciplines, with hallucination rates exceeding 98% for rarely cited papers and falling below 37% for highly cited ones. Our in-depth analysis further shows that these failures primarily reflect retrieval limitations rather than knowledge absence, and hidden-state probing of open-source models shows that factual prevalence is encoded in pre-generation representations, providing convergent mechanistic evidence for the prevalence-hallucination relationship. The code and data are available at https://github.com/quinnzhong1/dreaming-up-authors.
