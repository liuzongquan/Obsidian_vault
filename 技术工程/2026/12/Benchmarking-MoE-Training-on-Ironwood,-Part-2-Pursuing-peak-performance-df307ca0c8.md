---
title: "Benchmarking MoE Training on Ironwood, Part 2: Pursuing peak performance"
source: "Google Developers Blog"
category: "技术工程"
score: 82
published: ""
link: "https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/"
tags: ["DeepSeek-V3", "Ironwood TPU", "batch-split调度"]
---

# Benchmarking MoE Training on Ironwood, Part 2: Pursuing peak performance

Google Cloud 在 8192 颗 Ironwood TPU 上基准测试 DeepSeek-V3 671B 预训练，提出 batch-split 调度隐藏通信开销。

[阅读原文](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/)

## 内容

This blog post details how Google Cloud successfully benchmarked DeepSeek-V3 671B pretraining across up to 8,192 Ironwood (TPU7x) chips. It explains the introduction of batch-split scheduling to hide communication under compute and highlights optimizations for high-bandwidth memory (HBM) capacity, HBM bandwidth, and TensorCore efficiency to achieve peak performance.
