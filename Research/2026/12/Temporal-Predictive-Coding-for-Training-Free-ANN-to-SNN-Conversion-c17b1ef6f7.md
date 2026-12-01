---
title: "Temporal Predictive Coding for Training-Free ANN-to-SNN Conversion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39006"
tags: ["ANN-to-SNN", "脉冲神经网络", "预测编码"]
---

# Temporal Predictive Coding for Training-Free ANN-to-SNN Conversion

提出时序预测编码框架，将脉冲视为预测误差修正，降低ANN转SNN所需时间步与能耗。

[阅读原文](https://arxiv.org/abs/2611.39006)

## 内容

arXiv:2611.39006v1 Announce Type: new
Abstract: Spiking neural networks (SNNs) hold considerable promise owing to their low power consumption. Converting artificial neural networks (ANNs) into spiking counterparts provides an effective route to high-performance SNNs. However, the rate-coding schemes employed by many existing conversion methods necessitate more time steps than directly trained SNNs, resulting in increased energy consumption. In this work, we propose a brain-inspired Temporal Predictive Coding (TPC) framework for ANN-to-SNN conversion. TPC leverages temporal dynamics to predict the current state of neurons and treats discrete spikes purely as corrections to prediction errors. This approach improves the network's conversion accuracy and significantly reduces the required time-steps. Furthermore, we theoretically analyze the expected conversion error and derive the optimal analytical decision boundary for multi-threshold quantization. Based on this analysis, we incorporate a damping control mechanism to prevent error accumulation in deep networks. Experimental results across vision (CNNs and Transformers), language (BERT) and multimodal (Vision-Language Models) tasks demonstrate that the proposed TPC framework significantly improves accuracy while reducing time-steps and energy consumption, achieving state-of-the-art performance.
