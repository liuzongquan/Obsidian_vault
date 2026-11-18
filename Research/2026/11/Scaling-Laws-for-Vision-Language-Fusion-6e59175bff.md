---
title: "Scaling Laws for Vision-Language Fusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22351"
tags: ["视觉语言融合", "缩放定律", "早融合"]
---

# Scaling Laws for Vision-Language Fusion

论文分析视觉语言早融合与晚融合的学习动态，推导统一缩放定律，发现模型越大早融合越有优势。

[阅读原文](https://arxiv.org/abs/2611.22351)

## 内容

arXiv:2611.22351v1 Announce Type: cross
Abstract: Vision-language models (VLMs) have emerged as central foundation models combining multimodal perception with text comprehension. While VLMs are traditionally built via late fusion by continued pre-training an off-the-shelf language model on multimodal (image-text) data, mixing modalities from the start of pre-training (early fusion) has recently gained traction. However, the fundamental trade-offs between these paradigms remain poorly understood, resulting in expensive and heuristic-driven training recipes. In this paper, we systematically analyze the learning dynamics of these multimodal pre-training processes, showing that validation losses during vision-language fusion can be modeled by separating the base learning trajectory, where different data types contribute at distinct rates, from a distribution shift driven by the competition between modalities. We derive a scaling law that unifiedly describes these dynamics, enabling accurate loss predictions across mixture ratios, training steps, and model sizes. Crucially, our law characterizes the trade-off between early and late fusion: under a fixed data budget, early fusion preserves text performance while late fusion favors vision performance, yielding a trade-off that increasingly tilts toward early fusion as model size scales. Extensive experiments confirm that our scaling law reliably captures multimodal learning dynamics and governs fusion decisions.
