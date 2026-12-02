---
title: "Evaluating Super-Resolution Models for Real-World Sentinel-2 Applications: A Case Study"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01662"
tags: ["Sentinel-2", "超分辨率", "下游任务"]
---

# Evaluating Super-Resolution Models for Real-World Sentinel-2 Applications: A Case Study

评测多种超分模型在Sentinel-2与VENuS影像上的效果，发现超分预处理可提升田块边界检测。

[阅读原文](https://arxiv.org/abs/2612.01662)

## 内容

arXiv:2612.01662v1 Announce Type: new
Abstract: High-resolution Earth observation data are crucial for applications such as agriculture, urban planning, and environmental monitoring. Although commercial satellites provide sub-meter imagery, open-access alternatives like Sentinel-2 are limited to resolutions around 10m ground sampling distance, which is insufficient for many tasks. In this work, we investigate image super-resolution as a method to bridge this gap, enhancing downstream performance on freely available satellite data. We leverage two 16-bit single-band datasets, consisting of Sentinel-2 (20m to 10m) and VENuS (10m to 5m) images, to train and benchmark state-of-the-art SR methods, including transformer- and diffusion-based approaches, across multiple dataset mixes. These models are evaluated quantitatively using reference-based metrics (PSNR, SSIM) using ground-truth and no-reference scores (FID, NIQE) for native upscaling from 20m to 10m and 10m to 5m. We observe that different SR architectures present trade-offs between standard quantitative metrics and perceptual image quality. We further assess their impact on a practical downstream task: field boundary detection from Sentinel-2 imagery. Our experiments demonstrate that SR pre-processing improves quantitative fidelity and downstream task performance, enabling low-resolution satellites to compete more effectively with commercial imagery.
