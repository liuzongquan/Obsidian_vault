---
title: "Test-Time Latent Computation to Improve Visual Perception in Multimodal Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30480"
tags: ["Lobals", "潜在空间计算", "MLLM"]
---

# Test-Time Latent Computation to Improve Visual Perception in Multimodal Large Language Models

提出免训练解码方法Lobals，通过潜空间回看提升多模态模型视觉感知。

[阅读原文](https://arxiv.org/abs/2611.30480)

## 内容

arXiv:2611.30480v1 Announce Type: cross
Abstract: Recent work on Large Language Models (LLMs) suggests that reasoning capabilities can be enhanced at test time not only through longer token-level reasoning traces, but also through additional computation in latent space. This raises a natural question for Multimodal Large Language Models (MLLMs): can additional computation in latent space improve visual perception at test time? In this work, we first verify that MLLMs contain stable reusable layers that can be re-forwarded at inference time without disrupting normal generation. Based on this observation, we propose \textbf{Lo}ok \textbf{Ba}ck in the \textbf{L}atent \textbf{S}pace (\textbf{Lobals}), a training-free decoding method that identifies the contiguous layer window with the strongest visual-token attention and re-forwards through it, allowing the model to revisit visual evidence in latent space. We demonstrate that this latent-space revisit strategy can improve MLLMs' performance across diverse multimodal settings, including general vision-language tasks, visual hallucination tasks, and vision-centric tasks.
