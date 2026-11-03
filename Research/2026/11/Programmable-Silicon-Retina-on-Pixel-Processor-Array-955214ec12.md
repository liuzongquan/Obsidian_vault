---
title: "Programmable Silicon Retina on Pixel Processor Array"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.08370"
tags: ["硅视网膜", "SCAMP-5", "事件相机"]
---

# Programmable Silicon Retina on Pixel Processor Array

在SCAMP-5像素处理器阵列实现多级硅视网膜模型，降低事件率并提升显著性预测。

[阅读原文](https://arxiv.org/abs/2606.08370)

## 内容

arXiv:2606.08370v2 Announce Type: replace-cross
Abstract: Standard dynamic vision sensors approximate retinal processing by detecting temporal contrast changes, offering high speed and high dynamic range. In this work, we explore whether incorporating additional biologically inspired processing stages - specifically spatial filtering and gain control - can offer advantages for certain downstream tasks such as saliency prediction. We present the first implementation of a multi-stage Silicon Retina model on the SCAMP-5 Pixel Processor Array, along with a GPU-based simulation framework. We evaluate the performance of our model on Video Intensity Reconstruction and Video Saliency Prediction. While the bio-inspired model is less effective at reconstructing absolute intensity frames, it achieves a 13\% reduction in saliency prediction loss in comparison to standard DVS event representation, while reducing the event rate by approximately 47\%. These experiments are obtained using a lightweight $\approx 100$k-parameter FireNet-style network, adapted from event-based reconstruction to saliency prediction. These results suggest that the silicon retina's "information distillation" mechanism can achieve a more efficient representation for downstream neural networks, particularly in bandwidth-constrained edge applications.
