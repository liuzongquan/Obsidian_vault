---
title: "Meddies-PII: A Multilingual Framework for Personally Identifiable Information Extraction in Clinical De-identification"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 74
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.12544"
tags: ["Meddies-PII", "临床去标识", "多语言"]
---

# Meddies-PII: A Multilingual Framework for Personally Identifiable Information Extraction in Clinical De-identification

发布百万份、17种语言的合成临床文档数据集Meddies-PII，训练BIOES分类器在15个外部基准平均F1达0.827。

[阅读原文](https://arxiv.org/abs/2609.12544)

## 内容

arXiv:2609.12544v2 Announce Type: replace-cross
Abstract: Clinical de-identification relies on accurately identifying personally identifiable information (PII). However, manually annotated datasets are costly to construct, while existing synthetic alternatives often provide limited details about their generation process or rely on relatively simple synthesis strategies. We introduce Meddies-PII-Dataset, a corpus of one million synthetic clinical documents spanning seventeen languages and nine PII labels. The documents are generated using attribute-conditioned prompts and validated through thirteen deterministic gates that enforce structural and annotation consistency. To evaluate the dataset's utility, we train Meddies-PII-Model, a BIOES token classifier, and compare it with existing PII extraction systems using exact-match entity-level F1. Meddies-PII-Model achieves the highest performance among the evaluated systems on all reported benchmarks, with a mean F1 of 0.827 across fifteen external benchmarks, compared with 0.658 for the strongest baseline. Upon acceptance, we will publicly release the dataset, benchmark suite, model, generation framework, and evaluation code to support research on multilingual clinical de-identification.
