---
title: "UniDeblur: Unified Motion Deblurring via Fourier Convolution Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12941"
tags: ["UniDeblur", "傅里叶卷积", "去模糊"]
---

# UniDeblur: Unified Motion Deblurring via Fourier Convolution Learning

提出UniDeblur，在傅里叶空间做模糊自适应的全局滤波学习并通过多源数据构建与清洗，统一处理跨场景运动模糊。

[阅读原文](https://arxiv.org/abs/2610.12941)

## 内容

arXiv:2610.12941v3 Announce Type: replace
Abstract: Image deblurring is a fundamental task in computer vision, yet existing methods mainly specialize in isolated scenarios. Consequently, the deblurring performance of these models drops significantly across scenarios with different cameras and image contents. This motivates the development of a unified motion deblurring framework that can handle diverse blur patterns. To this end, we construct a multi-source dataset and develop a data pruning and quality control pipeline. Then, to restore blur images with various motion blur kernels across different scenarios, we propose a unified motion deblurring framework via Fourier Convolution Learning. Existing deblurring networks usually rely on pixel-level mappings and overlook the convolutional nature of blur. Thus, the network mostly fits the image content itself rather than learning the convolution process, making it difficult to handle multi-source blur images. Instead of relying on spatial mapping, we perform blur-adaptive global filter learning in Fourier space, which avoids the limited spatial support of kernel estimation. Extensive experiments demonstrate that our unified model effectively handles motion blurs across diverse sources and scenes, achieving competitive performance across both in-domain and OOD benchmarks. Code has been released at github.com/DeepMed-Lab-ECNU/Single-Image-Deblur.
