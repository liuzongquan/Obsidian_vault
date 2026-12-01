---
title: "Broad-Persistent Advising in Interactive Reinforcement Learning via Latent State Encoding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13712"
tags: ["Encoder BPA", "深度强化学习", "建议复用"]
---

# Broad-Persistent Advising in Interactive Reinforcement Learning via Latent State Encoding

提出Encoder BPA，用隐状态编码检索复用外部建议，提升深度交互强化学习效率。

[阅读原文](https://arxiv.org/abs/2611.13712)

## 内容

arXiv:2611.13712v3 Announce Type: replace
Abstract: Deep Interactive Reinforcement Learning (Deep IntRL) accelerates reinforcement learning training by incorporating external advice. However, conventional Deep IntRL uses each piece of advice only in the current step and discards it after a single interaction. Persistent Advising and Broad-Persistent Advising (BPA) extend this process by storing advice in persistent memory and reusing it in similar states through state generalisation based on K-means clustering. This research proposes Encoder BPA, which employs a latent encoder to retrieve and reuse advice. In this framework, a trained encoder is used to map a state sequence into a latent representation at every time step. Advice can be retrieved through latent comparison, together with a top-(k) aggregation and a consistency condition to improve reuse stability. Experimental results show that Encoder BPA improves learning efficiency and advice utilisation at an early stage of training compared with different Deep IntRL approaches, especially in complex and partially observable environments.
