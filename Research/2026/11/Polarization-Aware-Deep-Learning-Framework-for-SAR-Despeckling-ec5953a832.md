---
title: "Polarization Aware Deep Learning Framework for SAR Despeckling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10091"
tags: ["SAR去斑", "极化感知", "深度学习"]
---

# Polarization Aware Deep Learning Framework for SAR Despeckling

论文提出统一深度学习框架，用单一CNN与九通道极化协方差矩阵表示处理单/双/全极化SAR去斑，在三个不同传感器场景取得有竞争力结果。

[阅读原文](https://arxiv.org/abs/2611.10091)

## 内容

arXiv:2611.10091v2 Announce Type: replace-cross
Abstract: Speckle is an inherent characteristic of synthetic aperture radar (SAR) imagery that complicates image interpretation and the extraction of reliable information. Although deep-learning-based despeckling methods have demonstrated promising performance, their applicability across different polarimetric configurations is often limited by the need for specialized architectures or separate training procedures. This paper presents a unified deep-learning framework for despeckling single-, dual-, and full-polarization SAR data using a single trained convolutional neural network. The proposed approach adopts a common nine-channel representation of the polarimetric covariance matrix and a polarization-aware masking strategy to accommodate different configurations without modifying the network architecture. Qualitative and quantitative comparison on three different scenes from different sensors demonstrate competitive performance across the considered experiments and support the feasibility of a unified, polarization-flexible approach to SAR despeckling across different polarimetric configurations.
