---
title: "Benchmarking EEG Foundation Models for Decoding Alzheimer's Disease-Relevant Neural Dynamics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36759"
tags: ["EEG基础模型", "阿尔茨海默", "迁移评估"]
---

# Benchmarking EEG Foundation Models for Decoding Alzheimer's Disease-Relevant Neural Dynamics

基准测试六个EEG基础模型，发现可迁移脑状态与AD相关信号，但基因风险预测接近随机。

[阅读原文](https://arxiv.org/abs/2611.36759)

## 内容

arXiv:2611.36759v1 Announce Type: cross
Abstract: Early detection and measurement of Alzheimer's disease (AD) has the potential to delay disease progression, yet existing fluid-based and imaging diagnostic and monitoring approaches are often costly and typically used only after clinical symptoms appear. Electroencephalography (EEG) offers a low-cost, non-invasive and portable alternative, but substantial inter-subject variability has limited its potential as a practical screening tool. EEG foundation models (EEG-FMs), pre-trained on large-scale unlabeled datasets, offer the prospect of learning representations that generalize across individuals. However, their effectiveness on AD-related tasks remains largely unexplored. In this work, we benchmark six state-of-the-art EEG-FMs against a deep learning model trained from scratch. Using a minimal preprocessing pipeline and subject-independent cross-validation, we evaluate model performance across four levels of difficulty: basic brain states (eyes open/closed), AD detection (classification between AD and control), AD-relevant cognitive task dynamics (executive function, attention and short-term/working memory) and subtle pre-symptomatic genetic risk associated with the ApoE-{\epsilon}4 allele. We consider both full fine-tuning and head-only settings. Several EEG-FMs recover brain states and working-memory load, demonstrating strong transferability. Several models also retain these representations under head-only training. In contrast, prediction of genetic risk remains at chance level across all evaluated models. These findings establish that EEG-FMs can capture AD-relevant functional and pathological signals across unseen individuals and support their further evaluation as scalable biomarkers of AD diagnosis and disease progression in early-stage AD trials.
