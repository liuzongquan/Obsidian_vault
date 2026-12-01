---
title: "Asymmetric Coding for Ultrahigh Throughput Encoding (ACUTE)"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38089"
tags: ["ACUTE", "视频编码", "格向量量化"]
---

# Asymmetric Coding for Ultrahigh Throughput Encoding (ACUTE)

提出非对称编码ACUTE，编码端轻量格量化、解码端深度反量化与超分，支持超高吞吐高速摄像。

[阅读原文](https://arxiv.org/abs/2611.38089)

## 内容

arXiv:2611.38089v1 Announce Type: cross
Abstract: Thanks to steady advancement of the imaging sensor technology, modern cameras can achieve very high precision in space and time. However, increasing the video frame rate while maintaining high spatial resolution is an arduous task because of the limited memory bandwidth to handle the huge data flow from the sensor array. The compression algorithms for high speed cameras must have an encoder whose throughput at least matches camera's data rate. Also, the encoder needs to be simple enough for implementation in camera's hardware pipeline. On the other hand, the decoder is not constrained by the limited on-camera computational resources and battery life; it can work off line and use powerful computers, such as GPUs, to reconstruct high speed videos. In this research, we propose an Asymmetric Coding scheme for Ultrahigh Throughput Encoding (ACUTE). ACUTE consists of a simple and fast encoder that can compress raw sensor data as fast as they are read out. In contrast to the light-duty encoder, the ACUTE decoder is a heavy-duty deep decompression CNN model that can achieve good rate-distortion performance. The key technical innovation is gradient coding by fast 2D lattice vector quantization at the encoder and optimized deep dequantization and super-resolution at the decoder.
