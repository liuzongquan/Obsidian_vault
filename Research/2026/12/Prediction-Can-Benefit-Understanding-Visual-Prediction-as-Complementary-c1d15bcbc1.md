---
title: "Prediction Can Benefit Understanding: Visual Prediction as Complementary Supervision for Video LLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02876"
tags: ["视觉预测", "视频LLM", "自监督监督"]
---

# Prediction Can Benefit Understanding: Visual Prediction as Complementary Supervision for Video LLMs

论文在视频LLM训练中移除片段并预测其视觉特征，在0.8B到4B各规模上均提升MVBench、TempCompass与时序grounding指标最高3.4点。

[阅读原文](https://arxiv.org/abs/2612.02876)

## 内容

arXiv:2612.02876v1 Announce Type: new
Abstract: Learning to predict visual content that is not observed is a powerful source of self-supervision, yielding strong video representations. Video large language models (video LLMs), however, are trained almost entirely with language supervision; in the standard recipe, the video serves only as input and is never itself predicted. Prior work has unified visual generation and understanding in single models, yet whether such a visual prediction objective benefits understanding has not been systematically reported. In this work, we systematically investigate how visual prediction and understanding interact within a video LLM, asking whether visual prediction improves understanding. During model training, we remove a segment from a video and train the model to predict the visual features of that segment from the rest of the video and a description of the segment. A counterpart trained on the same data with language supervision alone serves as the control. At all three scales, from 0.8B to 4B, learning to predict improves every video understanding and temporal grounding benchmark we evaluate, with gains at 0.8B and 2B of up to 3.3 points on MVBench, 3.3 points on TempCompass and 3.4 points in mean grounding mIoU. Controlled ablations at multiple levels confirm that the gain is robust across design choices and data sources, and an analysis of the trained models shows how prediction benefits understanding. These results show that visual prediction can serve as a general supervision paradigm for video LLMs, complementing language with a signal drawn from the video itself.
