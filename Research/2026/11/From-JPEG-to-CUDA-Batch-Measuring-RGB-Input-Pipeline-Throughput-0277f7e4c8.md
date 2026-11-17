---
title: "From JPEG to CUDA Batch: Measuring RGB Input Pipeline Throughput"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.06635"
tags: ["DALI", "输入流水线", "吞吐基准"]
---

# From JPEG to CUDA Batch: Measuring RGB Input Pipeline Throughput

测量八种RGB图像输入流水线吞吐，DALI在34个共享配方上中位19.7批次每秒最快。

[阅读原文](https://arxiv.org/abs/2609.06635)

## 内容

arXiv:2609.06635v2 Announce Type: replace-cross
Abstract: We measure how many ready batches per second eight image input pipelines deliver to an NVIDIA L4. Each pipeline starts with RGB JPEG files and delivers synchronized CUDA float16 batches of 256 images. The benchmark contains 1314 measurements across 73 recipes. On the 34 recipes shared by all eight paths, DALI delivered a median of 19.7 batches/s and AlbumentationsX (AX) delivered 17.1. DALI was fastest on 34 of those recipes. Median peak process GPU memory was 1,872 MiB for DALI and 404 MiB for AX.
