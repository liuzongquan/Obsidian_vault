---
title: "TPU Model Design Considerations and Optimization Guide"
source: "Google Developers Blog"
category: "技术工程"
score: 76
published: ""
link: "https://developers.googleblog.com/tpu-model-design-considerations-and-optimization-guide/"
tags: ["TPU", "LatentMoE", "tpu-codesign"]
---

# TPU Model Design Considerations and Optimization Guide

Google 发布 tpu-codesign 指南，给出面向 TPU 的 LLM 与 MoE 模型设计与性能优化规则。

[阅读原文](https://developers.googleblog.com/tpu-model-design-considerations-and-optimization-guide/)

## 内容

The newly launched AI-Hypercomputer/tpu-codesign guide provides hardware-grounded design rules to help developers maximize performance on TPUs for LLMs and Mixture-of-Experts (MoE) workloads. Key principles include aligning reduction and output dimensions to 256 for systolic arrays, adopting LatentMoE to compress routed token traffic, and mapping parallel axes directly onto physical links.
