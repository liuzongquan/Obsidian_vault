---
title: "Pub2FedIE: Public biomedical adapter preparation for efficient federated clinical information extraction with large language models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37057"
tags: ["联邦学习", "临床信息抽取", "LoRA"]
---

# Pub2FedIE: Public biomedical adapter preparation for efficient federated clinical information extraction with large language models

提出Pub2FedIE先用公开生物医学数据预置LoRA适配器再做联邦临床适配，本地训练受限时提升显著。

[阅读原文](https://arxiv.org/abs/2611.37057)

## 内容

arXiv:2611.37057v1 Announce Type: new
Abstract: Clinical information extraction (IE) converts unstructured clinical narratives into structured patient information. Adapting large language models (LLMs) for IE requires task-specific annotations that are difficult to pool across institutions. Federated learning enables collaborative LLM adaptation without sharing raw clinical records. Existing approaches typically start with task-naive adapters and rely on local annotations to learn extraction. Pub2FedIE prepares reusable low-rank adaptation (LoRA) adapters on public biomedical named-entity recognition (NER) and relation extraction (RE) datasets. It uses supervised fine-tuning (SFT) or aggregation-aware meta-learning before federated adaptation on private clinical data. We evaluated NER and RE across local training budgets on MIMIC-III, MTSamples, and UT Physicians with Qwen3.5-9B and Llama-3.1-8B-Instruct. We used i2b2 as an independent external test set. Public preparation provided the largest benefit when local training was limited. At 30 steps per client, SFT followed by direct continuation improved mean source NER F1 over training without public preparation by 14.8 points for Qwen3.5 and 18.7 points for Llama3.1, with corresponding RE gains of 10.6 and 8.9 points. These gains progressively narrowed as local training increased. Direct continuation also consistently outperformed freezing the public adapter and learning a separate residual adapter. In addition, one-round SFT continuation with 30 private training steps per client outperformed one- and two-round baselines trained with 60 steps per client, requiring half as many private training steps and one fewer communication round than the two-round schedules. Public biomedical supervision can provide reusable starting points for federated LLM adaptation and reduce reliance on institution-specific training, particularly when local clinical training is constrained.
