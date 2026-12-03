---
title: "MambaEye: A Size-Agnostic Visual Encoder with Causal Sequential Processing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.19963"
tags: ["MambaEye", "视觉编码器", "相对位移嵌入"]
---

# MambaEye: A Size-Agnostic Visual Encoder with Causal Sequential Processing

提出基于Mamba2的因果序列视觉编码器，支持任意分辨率并保持线性时间与内存复杂度。

[阅读原文](https://arxiv.org/abs/2511.19963)

## 内容

arXiv:2511.19963v2 Announce Type: replace-cross
Abstract: Despite decades of progress, a truly input-size agnostic visual encoder-a fundamental characteristic of human vision-has remained elusive. We address this limitation by proposing \textbf{MambaEye}, a novel, causal sequential encoder that leverages the low complexity and causal-process based pure Mamba2 backbone. Unlike previous Mamba-based vision encoders that often employ bidirectional processing, our strictly unidirectional approach preserves the inherent causality of State Space Models, enabling the model to generate a prediction at any point in its input sequence. A core innovation is our use of relative move embedding, which encodes the spatial shift between consecutive patches, providing a strong inductive bias for translation invariance and making the model inherently adaptable to arbitrary image resolutions and scanning patterns. To achieve this, we introduce a novel diffusion-inspired loss function that provides dense, step-wise supervision, training the model to build confidence as it gathers more visual evidence. We demonstrate that MambaEye exhibits robust performance across a wide range of image resolutions, especially at higher resolutions such as $1536^2$ on the ImageNet-1K classification task. This feat is achieved while maintaining linear time and memory complexity relative to the number of patches.
