---
title: "Analyzing Multi-Layer Visual Representations of Large Vision-Language Models for Anomaly Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27128"
tags: ["LVLM多层特征", "异常检测", "特征融合"]
---

# Analyzing Multi-Layer Visual Representations of Large Vision-Language Models for Anomaly Detection

系统分析LVLM多层视觉表征在异常检测中的效果，讨论各层贡献与融合方式的选择依据。

[阅读原文](https://arxiv.org/abs/2611.27128)

## 内容

arXiv:2611.27128v1 Announce Type: new
Abstract: In this paper, we analyze multi-layer visual representations in large vision-language models (LVLMs) and examine the effectiveness of layer-wise features and multi-layer fusion for anomaly detection. Representative LVLMs connect visual encoder features to a language model through a projector. In this design, deep visual encoder features carry high-level semantics and alignment with text representations, whereas shallow and intermediate layers retain information relevant to vision-centric tasks, such as local appearance and fine-grained shape. It is therefore important to choose layer representations and fusion methods according to the nature of the downstream task. Focusing on anomaly detection, we compare layer-wise features and multi-layer fusion across multiple supervision levels and a variety of classifiers, and examine from several perspectives how multi-layer visual representations affect downstream performance. By analyzing the resulting performance differences, we further discuss the contribution of each layer representation to anomaly detection and provide empirical insights into representation selection for vision-centric tasks.
