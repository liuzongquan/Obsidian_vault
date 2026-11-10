---
title: "DonorRank: Donor Language Selection for Low-Resource Cross-Lingual Speech Recognition"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.11441"
tags: ["DonorRank", "低资源ASR", "供体语言"]
---

# DonorRank: Donor Language Selection for Low-Resource Cross-Lingual Speech Recognition

提出DonorRank学习排序框架，利用语言和数据集特征预测零样本ASR的供体语言，在印度和非洲语言语料上优于常见启发式。

[阅读原文](https://arxiv.org/abs/2608.11441)

## 内容

arXiv:2608.11441v2 Announce Type: replace
Abstract: Low-resource automatic speech recognition (ASR) often relies on cross-lingual transfer from higher-resource languages due to limited availability of transcribed speech. However, selecting an effective donor language is a nontrivial issue, particularly in settings with spontaneous speech, linguistic variation, and uneven resource availability. We present DonorRank, a learning-to-rank framework that uses linguistic and dataset-level features along with previously observed transfer outcomes to predict promising donor languages for zero-shot ASR. We evaluate DonorRank on two multilingual speech corpora of Indic and African languages. DonorRank produces informative donor rankings across both collections, outperforming common heuristics in the more closely related Indic setting while remaining competitive in the more linguistically diverse African setting. Our analysis reveals that effective donors are not always the closest linguistic relatives and that the most informative predictors vary across language collections. These findings highlight the value of learned donor selection for prioritizing transfer experiments in low-resource ASR. We will also release all of our evaluation results, feature matrices for all languages, scripts for training the DonorRank framework, and pairwise transfer performance matrices for our datasets.
