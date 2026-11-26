---
title: "Towards High-Resolution Industrial Image Anomaly Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.12931"
tags: ["HiAD", "异常检测", "高分辨率"]
---

# Towards High-Resolution Industrial Image Anomaly Detection

提出高分辨率工业图像异常检测框架HiAD，双分支融合多尺度异常线索。

[阅读原文](https://arxiv.org/abs/2508.12931)

## 内容

arXiv:2508.12931v2 Announce Type: replace
Abstract: Current anomaly detection methods primarily focus on low-resolution scenarios. For high-resolution images, conventional downsampling often misses subtle anomalies due to the loss of fine-grained discriminative information. Although recent studies have explored lightweight networks or image tiling with ensemble strategies, they still fall short of industrial requirements for both accuracy and efficiency. To address the above issues, we propose HiAD, a general framework for high-resolution anomaly detection that identifies anomalies of varying sizes under constrained computational resources. Specifically, HiAD employs a dual-branch architecture that integrates anomaly cues across different scales to comprehensively capture both subtle and large-scale anomalies. Furthermore, it incorporates a multi-resolution feature fusion module that injects multi-scale semantic context into patch-level representations, thereby suppressing ultrafine texture variations while retaining anomaly-relevant structural details. To improve adaptability and efficiency, HiAD constructs a detector pool with an adaptive strategy selection mechanism that automatically identifies the optimal detector assignment strategy for varying input data, enabling robust anomaly detection while effectively controlling computational costs. HiAD requires neither additional supervision nor auxiliary learnable parameters and can be seamlessly integrated with a wide range of anomaly detection methods. Extensive experiments are conducted on multiple high-resolution anomaly detection benchmarks, including the specifically constructed MVTec-HD, VisA-HD, and RealIAD-HD benchmarks, as well as the existing MVTec 2 benchmark. The results consistently demonstrate the effectiveness and superior performance of HiAD across diverse experimental settings. The code is available at https://github.com/cnulab/HiAD.
