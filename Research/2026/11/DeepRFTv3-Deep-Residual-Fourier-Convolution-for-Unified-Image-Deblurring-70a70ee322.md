---
title: "DeepRFTv3: Deep Residual Fourier Convolution for Unified Image Deblurring"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.12941"
tags: ["DeepRFTv3", "图像去模糊", "傅里叶卷积"]
---

# DeepRFTv3: Deep Residual Fourier Convolution for Unified Image Deblurring

提出统一运动去模糊框架DeepRFTv3，在傅里叶空间做模糊自适应全局滤波并构建多源数据集。

[阅读原文](https://arxiv.org/abs/2610.12941)

## 内容

arXiv:2610.12941v4 Announce Type: replace
Abstract: Image deblurring is a fundamental task in computer vision, yet existing methods mainly specialize in isolated scenarios. Consequently, the deblurring performance of these models drops significantly across scenarios with different cameras and image contents. This motivates the development of a unified motion deblurring framework that can handle diverse blur patterns. To this end, we construct a multi-source dataset and develop a data pruning and quality control pipeline. Then, to restore blur images with various motion blur kernels across different scenarios, we propose a unified motion deblurring framework via Fourier Convolution Learning. Existing deblurring networks usually rely on pixel-level mappings and overlook the convolutional nature of blur. Thus, the network mostly fits the image content itself rather than learning the convolution process, making it difficult to handle multi-source blur images. Instead of relying on spatial mapping, we perform blur-adaptive global filter learning in Fourier space, which avoids the limited spatial support of kernel estimation. Extensive experiments demonstrate that our unified model effectively handles motion blurs across diverse sources and scenes, achieving competitive performance across both in-domain and OOD benchmarks.
