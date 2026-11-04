---
title: "Calibration of Large Model Quantization based on HiFloat4 Format"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41112"
tags: ["HiFloat4", "量化校准", "HiGPTQ"]
---

# Calibration of Large Model Quantization based on HiFloat4 Format

针对HiFloat4分块浮点格式提出三种校准方法，与BF16精度差距缩至1%以内并优于NVFP4。

[阅读原文](https://arxiv.org/abs/2610.41112)

## 内容

arXiv:2610.41112v2 Announce Type: replace
Abstract: Quantization of Large Language Models (LLMs) has become increasingly important for reducing the computational costs and resource requirements for practical deployment. Growing interest in this area has motivated the community to move beyond 8-bit quantization towards 4-bit precision, leading to the development of customized 4-bit formats such as MXFP4 and NVFP4. Recently, HiFloat4 (HiF4) has emerged as a competitive alternative which adopts a Block Floating-Point (BFP) format with a three-level scaling hierarchy, thereby achieving a significantly larger dynamic range. While quantization can substantially reduce memory usage and accelerate inference, it frequently introduces accuracy degradation. Calibration is therefore essential for narrowing the performance gap between low-precision quantized models and their full-precision counterparts. Nevertheless, existing calibration methods are mainly designed and validated using integer-precision formats, such as INT4, lacking support for HiF4 due to its hierarchical BFP structure. In this paper, we investigate three calibration approaches, namely HiGPTQ, HiAutoRound, and HiFlatQuant, to further enhance model quantization based on the HiF4 format. Extensive experiment s demonstrate that all three proposed approaches improve inference accuracy compared with direct HiF4 conversion, reducing the gap between HiF4 and BF16 to less than 1% and outperforming the state-of-the-art NVFP4 format across various models and downstream tasks.
