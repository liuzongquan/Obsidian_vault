---
title: "Fake-X-RayVerse: Detecting Subtle Anomalies and Fine-Grained Deepfakes in Medical Radiographs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37000"
tags: ["医学深度伪造", "MIMIC-CXR", "多模态评估"]
---

# Fake-X-RayVerse: Detecting Subtle Anomalies and Fine-Grained Deepfakes in Medical Radiographs

系统评估三条多模态胸片深度伪造生成管线，发现自动指标与人类可辨识度存在明显差距。

[阅读原文](https://arxiv.org/abs/2611.37000)

## 内容

arXiv:2611.37000v1 Announce Type: cross
Abstract: Multimodal medical deepfakes that jointly generate or manipulate chest X-Rays (CXRs) and their associated radiology reports pose a distinct challenge: individually plausible modalities may still be clinically inconsistent with each other or with the intended pathology. We present a systematic evaluation of multimodal CXR deepfakes using both AI model-based and human evaluation. Using MIMIC-CXR, we evaluate three generation pipelines, CXR-IRGen, ProgEmu, and a Qwen-based image-editing and report-generation pipeline, across four dimensions: image-report coherence, pathology label fidelity, image distributional fidelity, and report quality. CXR-IRGen performs strongest on most automated metrics, while ProgEmu achieves higher image distributional fidelity. In contrast, human raters find Qwen-generated samples hardest to distinguish from real images, revealing a gap between automated metrics and human detectability. All three generation methods also exhibit substantial degradation in image-report coherence compared with real data. These findings reveal a gap between automated measures of generative fidelity and human detectability, and highlight the need for multimodal, clinically grounded benchmarks for evaluating medical deepfakes.
