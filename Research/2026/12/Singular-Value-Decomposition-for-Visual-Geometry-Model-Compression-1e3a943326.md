---
title: "Singular Value Decomposition for Visual Geometry Model Compression"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00946"
tags: ["SVD^3", "模型压缩", "VGGT"]
---

# Singular Value Decomposition for Visual Geometry Model Compression

提出免训练数据自适应低秩分解框架SVD^3，在VGGT与π^3上减少30%以上推理开销且性能退化小于固定比例压缩。

[阅读原文](https://arxiv.org/abs/2612.00946)

## 内容

arXiv:2612.00946v1 Announce Type: new
Abstract: Feed-forward visual geometry models have recently shown remarkable capability in jointly predicting diverse geometric attributes, providing a general geometric foundation for human-centric perception tasks involving people, actions, and their surrounding environments. Yet, this accuracy often comes at a high computational cost, hindering their use in latency-sensitive settings requiring efficient geometric perception of humans and their surrounding scenes. We analyze that linear projections in attention and MLP layers dominate the inference workload, contributing the majority of total FLOPs. In this work, we adapt low-rank weight decomposition to feed-forward visual geometry models using singular value decomposition (SVD), aiming to reduce computational complexity and improve inference efficiency. While SVD offers an effective way to lower both parameter count and FLOPs, we show that fixed-ratio compression is inherently suboptimal, since the importance of singular components varies considerably across input samples. Motivated by this observation, we propose \textbf{SVD$^3$}, a training-free, data-adaptive compression framework for visual geometry models. SVD$^3$ combines entropy-guided rank allocation with input-adaptive retention mapping: the former determines layer-wise low-rank decompositions under a predefined compute budget, while the latter assigns each input a discrete retention ratio based on statistics estimated from a calibration set. Extensive experiments on VGGT and $\pi^3$ show that SVD$^3$ reduces inference cost by over 30\%, with substantially smaller performance degradation than fixed-ratio compression baselines. Source code is included in the supplementary material.
