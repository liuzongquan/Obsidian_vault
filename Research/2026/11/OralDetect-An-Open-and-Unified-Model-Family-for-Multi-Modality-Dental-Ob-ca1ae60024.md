---
title: "OralDetect: An Open and Unified Model Family for Multi-Modality Dental Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36898"
tags: ["OralDetect", "口腔检测", "跨模态"]
---

# OralDetect: An Open and Unified Model Family for Multi-Modality Dental Object Detection

OralDetect构建约71.9万牙科图文对，并通过模态特殊词和语义校准实现跨模态开放词汇口腔检测。

[阅读原文](https://arxiv.org/abs/2611.36898)

## 内容

arXiv:2611.36898v1 Announce Type: new
Abstract: Vision-language foundation models excel on general-domain, vision-centric benchmarks, yet computer-aided oral image analysis is clinically important and practical but remains underexplored. General models lack oral domain knowledge, and oral diagnosis relies on multiple fine-grained semantics. Especially in the cross-modality clinical setting, where the same textual concept maps to different visual evidence across modalities, e.g., ``caries'' denotes a discolored surface in an intraoral photograph but a radiolucency on a radiograph. Consequently, general-domain detectors transfer poorly, and naively fine-tuning general foundation models with multi-modal datasets may conflate text semantics with visual semantics. To this end, we present OralDetect Suite, an open model family for open-vocabulary oral condition detection across modalities. We curate and purify 718,839 dental image-text pairs, 466,951 of them diagnostic images from eight modalities, and pretrain OralDetect, which couples an OralCLIP vision-language model with an OralBERT text encoder. To address the cross-modality gap, we inject a modality special token into the vision tower and a modality-conditioned semantic calibration module into the text tower. We further build cross-modality benchmarks for open-vocabulary detection and vision-language retrieval. Our proposed OralDetect family surpasses general-domain and domain-specific baselines on both benchmarks. All data, benchmarks, and models will be released to the community.
