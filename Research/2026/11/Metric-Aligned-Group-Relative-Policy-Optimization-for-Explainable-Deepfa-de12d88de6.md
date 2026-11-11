---
title: "Metric-Aligned Group Relative Policy Optimization for Explainable Deepfake Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14436"
tags: ["GRPO", "可解释检测", "Deepfake"]
---

# Metric-Aligned Group Relative Policy Optimization for Explainable Deepfake Detection

提出指标对齐GRPO优化可解释深伪检测，复杂BERTScore-F1从0.686升至0.712。

[阅读原文](https://arxiv.org/abs/2611.14436)

## 内容

arXiv:2611.14436v1 Announce Type: new
Abstract: Deepfake detectors are commonly evaluated on real/fake classification alone, but real-world applications require explanations of the visual evidence behind each prediction. Joint vision-language models struggle with authenticity assessment, producing "real" narratives for manipulated images. To address this, we propose a decoupled predict-then-explain pipeline as our submission to the ACM Multimedia 2026 Explainable Deepfake Detection Challenge, with methods trained and evaluated on the XPlainVerse benchmark. A vision-foundation-model ensemble first classifies the image, then a Qwen3-VL-8B model generates a decision-conditioned explanation of the visual evidence. For fake images, a second Qwen3-VL-8B compresses that text into a short non-expert summary without using the image. We further apply metric-aligned Group Relative Policy Optimization (GRPO) to optimize both explainers against the challenge criteria. Under matched conditions, GRPO raises complex BERTScore-F1 from 0.686 to 0.712 and also improves grounding (entity and evidence F1); our submission ranked first on complex BERTScore-F1 and seventh overall.
