---
title: "TPU Model Design Considerations and Optimization Guide"
source: "Google Developers Blog"
category: "技术工程"
score: 78
published: ""
link: "https://developers.googleblog.com/tpu-model-design-considerations-and-optimization-guide/"
tags: ["TPU", "LatentMoE", "脉动阵列"]
---

# TPU Model Design Considerations and Optimization Guide

Google发布TPU软硬件协同设计指南，给出LLM与MoE负载下的维度对齐、LatentMoE等优化原则。

[阅读原文](https://developers.googleblog.com/tpu-model-design-considerations-and-optimization-guide/)

## 内容

The newly launched AI-Hypercomputer/tpu-codesign guide provides hardware-grounded design rules to help developers maximize performance on TPUs for LLMs and Mixture-of-Experts (MoE) workloads. Key principles include aligning reduction and output dimensions to 256 for systolic arrays, adopting LatentMoE to compress routed token traffic, and mapping parallel axes directly onto physical links.
