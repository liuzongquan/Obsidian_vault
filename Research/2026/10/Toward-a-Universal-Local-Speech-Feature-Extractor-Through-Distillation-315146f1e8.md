---
title: "Toward a Universal Local Speech Feature Extractor Through Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24424"
tags: ["语音特征提取", "知识蒸馏", "SUPERB"]
---

# Toward a Universal Local Speech Feature Extractor Through Distillation

论文通过从 HuBERT、data2vec、WavLM 蒸馏训练两层通用语音特征提取器，仅需 CNN 3% 的 MACs 即可带来 20% 以上推理加速。

[阅读原文](https://arxiv.org/abs/2610.24424)

## 内容

arXiv:2610.24424v1 Announce Type: new
Abstract: Self-supervised speech models commonly consist of a set of convolutional neural network (CNN) layers used as a local feature extractor, followed by transformer layers. The CNN layers are computationally demanding, and are also similar across models and resemble the much simpler mel spectral features. We hypothesize that the CNN layers can be replaced by a simple, universal model. To test this hypothesis, we learn a two-layer feature extractor via distillation from one or more teacher models (HuBERT, data2vec, and WavLM). Experiments on SUPERB(-SG) benchmark tasks show that our model largely retains the performance of the teacher models and can also be used in an unseen model (wav2vec 2.0). Our feature extractor requires only 3% of the MACs of the CNNs, resulting in a $>$20% overall inference runtime reduction.
