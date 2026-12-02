---
title: "AGORA: Sample-Efficient Aggregation of LLM Judges with Heterogeneous Reliability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05556"
tags: ["AGORA", "LLM评审", "项目反应理论"]
---

# AGORA: Sample-Efficient Aggregation of LLM Judges with Heterogeneous Reliability

AGORA用项目反应理论聚合LLM评审，在有限样本下更准确估计题目质量与评审可靠性。

[阅读原文](https://arxiv.org/abs/2611.05556)

## 内容

arXiv:2611.05556v3 Announce Type: replace
Abstract: Large language models (LLMs) are widely used as judges to evaluate generative systems, yet their reliability, defined as the ability to distinguish differences in item quality, varies substantially across judges and evaluation dimensions. Aggregating their ratings is particularly challenging when only a limited number of items are available and human labels are absent. Existing methods either ignore differences in judge reliability, as in mean aggregation, or require estimating many parameters from limited data, as in Dawid-Skene. We propose AGORA (Aggregation of Reliability-weighted Assessments), an unsupervised method that jointly estimates latent item qualities and dimension-specific judge reliabilities from observed ratings alone. Grounded in item response theory, AGORA exploits the ordinal structure of rating scales to reduce the number of parameters per judge from quadratic to linear in the number of rating categories, while leveraging correlations across evaluation dimensions. Theoretically, we show that AGORA achieves greater accuracy gains over mean aggregation with fewer items as judges vary more widely in reliability, and is more sample-efficient than Dawid-Skene even when both models are correctly specified. Across three benchmarks, AGORA achieves the highest correlation with human ratings among the evaluated score aggregators at both small and full sample sizes, while its pairwise extension matches or outperforms existing baselines.
