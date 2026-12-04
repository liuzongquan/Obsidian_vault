---
title: "FedRAPP: Federated Test-Time Prompt Tuning for Vision-Language Models with Reliability-Aware Prompt Personalization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.23705"
tags: ["FedRAPP", "联邦提示学习", "测试时适配"]
---

# FedRAPP: Federated Test-Time Prompt Tuning for Vision-Language Models with Reliability-Aware Prompt Personalization

首次系统研究无源联邦测试时提示微调，提出可靠性感知个性化聚合FedRAPP应对非IID漂移。

[阅读原文](https://arxiv.org/abs/2610.23705)

## 内容

arXiv:2610.23705v2 Announce Type: replace
Abstract: Federated prompt learning enables vision-language models like CLIP to collaboratively adapt lightweight soft prompts across distributed clients without sharing raw data. However, existing federated prompt learning methods are designed primarily for supervised settings with labeled client data and assumed stable training distributions. At test time, source-free federated prompt tuning remains largely unexplored. Clients may receive unlabeled samples with heterogeneous, often non-IID distributions that differ across clients and from the source training distribution, causing locally adapted prompts to drift in different directions and reducing the effectiveness of federated aggregation. In this work, we explore Source-Free Federated Test-Time Prompt Tuning (SF-FTTPT), where distributed clients collaboratively adapt soft prompts on unlabeled test streams without access to source data. We analyze seven existing federated methods in conjunction with four local test-time prompt tuning methods in this setting. Our analysis reveals that existing federated methods provide limited benefit over independent client adaptation under heterogeneous client distributions, and that the benefit of federation strongly depends on the local adaptation method. To address this challenge, we propose FedRAPP, a personalized aggregation framework that combines reliability-aware client assessment, server-side exponential moving-average prompt memory, and similarity-guided peer aggregation. FedRAPP selectively incorporates information from reliable and compatible clients while preserving local specialization, enabling more robust adaptation under distribution shift. Experiments across nine CLIP benchmark datasets and five ImageNet variants demonstrate that FedRAPP consistently outperforms existing federated methods under heterogeneous client distributions, at a small communication and computation overhead.
