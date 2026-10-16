---
title: "AI Knows Where You Are: Exposure, Bias, and Inference in Multimodal Geolocation with KoreaGEO"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2506.03371"
tags: ["KoreaGEO", "VLM地理定位", "隐私风险"]
---

# AI Knows Where You Are: Exposure, Bias, and Inference in Multimodal Geolocation with KoreaGEO

发布KoreaGEO基准，评估VLM图像地理定位隐私风险，发现输入模态比模型规模影响更大。

[阅读原文](https://arxiv.org/abs/2506.03371)

## 内容

arXiv:2506.03371v2 Announce Type: replace
Abstract: Recent advances in vision-language models (VLMs) have enabled accurate image-based geolocation, raising serious concerns about location privacy risks in everyday social media posts. Yet, a systematic evaluation of such risks is still lacking: existing benchmarks show coarse granularity, linguistic bias, and a neglect of multimodal privacy risks. To address these gaps, we introduce KoreaGEO, the first fine-grained, multimodal, and privacy-aware benchmark for geolocation, built on Korean street views. The benchmark covers four socio-spatial clusters and nine place types with rich contextual annotations and two captioning styles that simulate real-world privacy exposure. To evaluate mainstream VLMs, we design a three-path protocol spanning image-only, functional-caption, and high-risk-caption inputs, enabling systematic analysis of localization accuracy, spatial bias, and reasoning behavior. Results show that input modality exerts a stronger influence on localization precision and privacy exposure than model scale or architecture, with high-risk captions substantially boosting accuracy. Moreover, they highlight structural prediction biases toward core cities.
