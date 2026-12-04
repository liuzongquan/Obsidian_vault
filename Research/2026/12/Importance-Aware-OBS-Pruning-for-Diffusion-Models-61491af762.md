---
title: "Importance-Aware OBS Pruning for Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.20048"
tags: ["OBS剪枝", "扩散模型压缩", "重要性图"]
---

# Importance-Aware OBS Pruning for Diffusion Models

提出免训练的扩散模型重要性感知剪枝，将空间重要性图引入修剪目标使参数排序对齐感知相关性，MS-COCO上高压缩率下保持主体保真与结构正确。

[阅读原文](https://arxiv.org/abs/2607.20048)

## 内容

arXiv:2607.20048v4 Announce Type: replace
Abstract: We propose importance-aware pruning for diffusion models, a training-free framework that prioritizes preserving parameters critical to semantically salient image regions. To do so, we incorporate spatial importance maps -- derived from conditioning signals or model attention -- into the pruning objective. This produces parameter rankings aligned with perceptual relevance rather than uniform reconstruction error. On MS-COCO dataset, our proposed approach consistently retains subject fidelity and structural correctness at high compression ratios where conventional pruning causes visible degradation. These results demonstrate that content-aware objectives are key to perceptually faithful compression of generative models.
