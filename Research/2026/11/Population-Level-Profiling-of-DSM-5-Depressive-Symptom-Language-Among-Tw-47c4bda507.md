---
title: "Population-Level Profiling of DSM-5 Depressive Symptom Language Among Twitter Users With Self-Reported ADHD or ASD: Exploratory Study Using Natural Language Processing and Statistical Analysis"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.05626"
tags: ["DSM-5", "抑郁症状", "Qwen3-8B"]
---

# Population-Level Profiling of DSM-5 Depressive Symptom Language Among Twitter Users With Self-Reported ADHD or ASD: Exploratory Study Using Natural Language Processing and Statistical Analysis

用零样本分类器与Qwen3-8B搭建筛选管线，分析自报ADHD/ASD用户推文中抑郁症状语言差异。

[阅读原文](https://arxiv.org/abs/2607.05626)

## 内容

arXiv:2607.05626v2 Announce Type: replace
Abstract: Depression frequently co-occurs with attention-deficit/hyperactivity disorder (ADHD) and autism spectrum disorder (ASD), but how depressive symptoms are expressed by people with these conditions is underexplored. We examined whether Twitter users self-reporting ADHD or ASD differ in language related to the nine DSM-5 depressive symptoms. We analysed 1,282,437 tweets (2020-2021) from 792 users. Tweets were screened for depressive relevance by a zero-shot classifier combined with a locally run large language model (Qwen3-8B) and classified into the nine symptoms by MentalRoBERTa fine-tuned on the ReDSM5 corpus. The pipeline was tuned on two stratified samples of 500 tweets and internally validated against human-adjudicated labels on 150 of these tweets. User-level profiles (582 users) were compared with L1-penalised logistic regression, nested cross-validation, bootstrap stability analysis, per-symptom effect sizes, and co-occurrence analysis. A baseline pipeline with a natural language inference filter reached a precision of only 0.09-0.13, whereas the final pipeline reached precision 0.48-0.59 and F1 0.55-0.68. Discrimination between groups was modest (nested ROC-AUC 0.60-0.62). Language related to suicidal ideation was more frequent among ASD users and language related to cognitive issues among ADHD users; both differences were small but robust across sensitivity analyses. These exploratory findings describe how depressive symptoms are expressed online, not their clinical prevalence.
