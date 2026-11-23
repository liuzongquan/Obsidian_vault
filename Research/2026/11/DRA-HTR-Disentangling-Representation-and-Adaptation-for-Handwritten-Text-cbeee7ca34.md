---
title: "DRA-HTR: Disentangling Representation and Adaptation for Handwritten Text Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18143"
tags: ["DRA-HTR", "手写文本识别", "无监督域适应"]
---

# DRA-HTR: Disentangling Representation and Adaptation for Handwritten Text Recognition

提出无监督生成式域适应DRA-HTR及LLM后校正DRAL-HTR；七数据集平均降低CER 13.52个百分点，提升训练稳定性。

[阅读原文](https://arxiv.org/abs/2611.18143)

## 内容

arXiv:2611.18143v2 Announce Type: replace
Abstract: Handwritten text recognition (HTR), particularly when applied to historical documents, remains challenging due to the scarcity of annotated data and the substantial domain shifts caused by variations in handwriting styles, document degradation, acquisition conditions, and linguistic characteristics. While large amounts of unlabeled target-domain data are often available, effectively exploiting them requires adaptation strategies tailored to the specific requirements of HTR. We propose DRA-HTR, an unsupervised generative domain adaptation pipeline specifically designed for HTR and built upon the DRANet framework. The proposed approach combines source-domain pretraining, unsupervised adaptation to the visual characteristics of the target domain, relying on the generation of target-style source samples for task-specific training. We further investigate the integration of post-HTR correction to complement visual adaptation with language adaptation, relying on large language models, which we introduce as DRAL-HTR. The proposed framework is evaluated across seven HTR datasets spanning four languages, using a single set of hyperparameters for all source-target combinations. The recognition model achieves state-of-the-art performance on four datasets and competitive results on the remaining three. In addition, the proposed DRA-HTR establishes a new state-of-the-art for domain adaptation across all seven datasets and substantially improves overall robustness and training stability compared to the original DRANet framework: it reduces the Character Error Rate (CER) in average by 13.52 percentage points, and the average standard deviation decreases from 7.23 to 1.11 percentage points. Finally, post-HTR correction further reduces the CER by 2.16 percentage points. Code is available at https://github.com/FIorentI/DRA-HTR-Disentangling-Representation-and-Adaptation-for-Handwritten-Text-Recognition.
