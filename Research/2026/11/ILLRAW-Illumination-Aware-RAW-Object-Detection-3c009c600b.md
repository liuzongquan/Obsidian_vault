---
title: "ILLRAW: Illumination-Aware RAW Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02995"
tags: ["ILLRAW", "RAW目标检测", "光照感知"]
---

# ILLRAW: Illumination-Aware RAW Object Detection

提出光照感知端到端RAW目标检测框架，用光照掩码与Bayer通道嵌入直接学习检测导向特征。

[阅读原文](https://arxiv.org/abs/2611.02995)

## 内容

arXiv:2611.02995v1 Announce Type: new
Abstract: Existing RAW-based detectors typically introduce learnable ISP modules to convert RAW inputs into sRGB-like formats to fit off-the-shelf detectors. However, this RAW-to-sRGB paradigm decouples representation learning from the downstream detection task. Crucially, it forces the network to inherit human-centric visual priors while discarding intrinsic RAW advantages, such as linear sensor responses and high-bit-depth, minimally processed scene cues. In this paper, we propose \textbf{ILLRAW}, an \textbf{ILL}umination-aware end-to-end \textbf{RAW} object detection framework. Instead of reconstructing visually plausible sRGB images, ILLRAW directly learns detection-oriented RAW features through a lightweight feature adapter inserted at the input stage of existing detectors. ILLRAW estimates an illumination mask and introduces channel-sensitive embeddings to model Bayer-channel responses. These features are fused by an illumination attention fusion module. Experiments show clear improvements on the diverse AODRaw benchmark and competitive performance on LOD and PascalRAW, with particularly strong results under dark exposure.
