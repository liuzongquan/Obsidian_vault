---
title: "TPU Model Design Considerations and Optimization Guide"
source: "Google Developers Blog"
category: "技术工程"
score: 72
published: ""
link: "https://developers.googleblog.com/tpu-model-design-considerations-and-optimization-guide/"
tags: ["TPU", "LatentMoE", "模型设计"]
---

# TPU Model Design Considerations and Optimization Guide

谷歌发布 tpu-codesign 指南，给出对齐 256 维度、采用 LatentMoE 等 TPU 上 LLM/MoE 设计规则。

[阅读原文](https://developers.googleblog.com/tpu-model-design-considerations-and-optimization-guide/)

## 内容

The newly launched AI-Hypercomputer/tpu-codesign guide provides hardware-grounded design rules to help developers maximize performance on TPUs for LLMs and Mixture-of-Experts (MoE) workloads. Key principles include aligning reduction and output dimensions to 256 for systolic arrays, adopting LatentMoE to compress routed token traffic, and mapping parallel axes directly onto physical links.
