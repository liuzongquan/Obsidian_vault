---
title: "Do VLAs Know They Will Fail? Interpretable Success and Failure Patterns in Physical AI Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32208"
tags: ["VLA", "稀疏自编码器", "失败预测"]
---

# Do VLAs Know They Will Fail? Interpretable Success and Failure Patterns in Physical AI Systems

用OpenVLA激活的SAE表示预测任务失败并定位成败相关行为的时序区间，配VLM生成行为描述。

[阅读原文](https://arxiv.org/abs/2610.32208)

## 内容

arXiv:2610.32208v1 Announce Type: cross
Abstract: Vision-Language-Action (VLA) models have emerged as powerful general-purpose robot policies, but their successes and failures remain difficult to diagnose and understand. In this work, we show that sparse autoencoder (SAE) representations of OpenVLA activations contain outcome-predictive information and can be used to predict task failure before the robot reaches an unrecoverable state. Moreover, to provide insights into what common behaviors may contribute to these outcomes, we identify individual SAE features whose strong activations are associated with specific stages of success or failure, and uncover recurring behavioral patterns by localizing temporal intervals where these features exhibit significant activation changes. We further develop a VLM-based interpretation pipeline to generate behavioral descriptions of these patterns and validate their correspondence to feature activations on held-out intervals.
