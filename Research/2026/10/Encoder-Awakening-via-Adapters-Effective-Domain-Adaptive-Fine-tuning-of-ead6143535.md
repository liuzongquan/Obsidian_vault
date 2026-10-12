---
title: "Encoder Awakening via Adapters: Effective Domain-Adaptive Fine-tuning of Speech-LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.17981"
tags: ["EAVA", "适配器", "语音LLM微调"]
---

# Encoder Awakening via Adapters: Effective Domain-Adaptive Fine-tuning of Speech-LLMs

提出EAVA域自适应微调，在语音编码器各层插入轻量适配器并联合LoRA微调，三个域偏移ASR数据集达SOTA。

[阅读原文](https://arxiv.org/abs/2609.17981)

## 内容

arXiv:2609.17981v2 Announce Type: replace-cross
Abstract: Speech Large Language Models (Speech-LLMs), typically built from a pre-trained speech encoder, a modality projector, and an LLM fine-tuned with Low-Rank Adapters (LoRA), have shown strong Automatic Speech Recognition (ASR) performance on general-domain speech. However, adapting them to domain-shifted speech, such as child or dialectal speech, remains challenging under limited target-domain data. Given the dominant role of the LLM in Speech-LLMs, with cross-entropy loss applied only at the LLM output, the speech encoder may receive insufficient adaptation to new acoustic conditions. In this paper, we propose Encoder Awakening via Adapters (EAVA), a simple yet effective domain-adaptive fine-tuning method for Speech-LLM-based ASR. First, lightweight adapters are inserted into each encoder layer and trained exclusively, enabling target-domain acoustic knowledge to be incorporated into the encoder while preserving its pre-trained knowledge. Second, the full model is jointly fine-tuned on the target domain with LoRA applied to the LLM. Experiments on three domain-shifted ASR datasets, covering child and dialectal speech, show that EAVA consistently outperforms vanilla fine-tuning and other baselines, achieving new state-of-the-art performance.
