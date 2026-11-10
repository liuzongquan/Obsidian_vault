---
title: "Exploring the Capabilities of Large Language Model Encoders for Image-Text Retrieval in Chest X-rays"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.15234"
tags: ["胸部X光", "图文检索", "LLM编码器"]
---

# Exploring the Capabilities of Large Language Model Encoders for Image-Text Retrieval in Chest X-rays

为胸片报告构建领域适配双向LLM文本编码器，在160万配对研究上提升图文检索与外部泛化。

[阅读原文](https://arxiv.org/abs/2509.15234)

## 内容

arXiv:2509.15234v3 Announce Type: replace
Abstract: Multimodal learning from paired medical images and clinical text is a central challenge in medical data-driven informatics, where effective cross-modal alignment is critical for scalable analysis and retrieval. In chest radiography, vision-language pretraining is constrained by heterogeneous radiology reports that contain abbreviations, impression-only notes, and institution-specific writing styles. Unlike general-domain settings, naively aggregating large collections of noisy reports can plateau or even degrade multimodal learning when reporting styles differ substantially. We propose a domain-adapted bidirectional large language model text encoder for chest radiograph reports, trained with masked token prediction and supervised contrastive learning on stylistically diverse but clinically equivalent report variants to produce robust, generalizable text embeddings. We then integrate this encoder into a dual-tower contrastive vision-language framework using parameter-efficient adaptation to improve image-text alignment. Across 1.6 million paired studies from public datasets and a de-identified hospital cohort, the proposed models improve bidirectional retrieval accuracy and external generalization, achieving GREEN scores of 0.308 on MIMIC-CXR and 0.618 on Open-I, while reducing the degradation observed when abbreviation-rich, impression-only hospital reports are added to training.
