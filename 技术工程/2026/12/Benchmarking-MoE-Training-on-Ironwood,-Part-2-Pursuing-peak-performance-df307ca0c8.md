---
title: "Benchmarking MoE Training on Ironwood, Part 2: Pursuing peak performance"
source: "Google Developers Blog"
category: "技术工程"
score: 82
published: ""
link: "https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/"
tags: ["Ironwood", "DeepSeek-V3", "MoE训练"]
---

# Benchmarking MoE Training on Ironwood, Part 2: Pursuing peak performance

Google Cloud 披露在最多 8192 颗 Ironwood TPU 上预训练 DeepSeek-V3 671B 的优化细节与批次拆分调度。

[阅读原文](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/)

## 内容

This blog post details how Google Cloud successfully benchmarked DeepSeek-V3 671B pretraining across up to 8,192 Ironwood (TPU7x) chips. It explains the introduction of batch-split scheduling to hide communication under compute and highlights optimizations for high-bandwidth memory (HBM) capacity, HBM bandwidth, and TensorCore efficiency to achieve peak performance.
