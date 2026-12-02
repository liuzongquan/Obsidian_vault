---
title: "E-NeuroNet: An Efficient 3D Convolutional Neural Network for Fast and Accurate Segmentation of Neuroimages"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01606"
tags: ["E-NeuroNet", "3D CNN", "脑区分割"]
---

# E-NeuroNet: An Efficient 3D Convolutional Neural Network for Fast and Accurate Segmentation of Neuroimages

提出全3D卷积网络E-NeuroNet分割脑区，仅需17.2GB内存，GPU上不到1秒完成。

[阅读原文](https://arxiv.org/abs/2612.01606)

## 内容

arXiv:2612.01606v1 Announce Type: new
Abstract: Brain image parcellation is a key pre-requisite for volumetric analysis of brain structures in both diagnostic and therapeutic investigations. Manual parcellation is tedious and time-consuming, which motivated the development of automated methods. The most widely used tool, FreeSurfer, is computationally intensive and relies on a single atlas. Deep learning alternatives have been successful in segmentation, but most use Convolutional Neural Networks (CNNs) on two-dimensional (2D) slices or three-dimensional (3D) patches. Fully 3D CNNs are limited by memory, compute, and the need for large annotated datasets. In this work, we propose E-NeuroNet, a novel fully 3D CNN with reduced memory, computational, and annotation requirements. The architecture extends the 2D ResNeXt encoder into a 3D encoder-decoder with deep residual learning, and uses summation-based skip connections (rather than concatenation or max-pooling) to significantly reduce trainable parameters while preserving contextual information along all three image dimensions. The network requires only 17.2 GB of memory and produces a parcellation in under 1 second on a standard GPU and under 1 minute on a standard CPU. We further show that E-NeuroNet has superior generalization and robustness to image noise, contrast, resolution, sample age group, and anatomical distortion compared to slice-based counterparts. To address the requirement of high-quality annotated data, we introduce a registration-based data augmentation strategy and show that it outperforms the standard elastic-deformation-based augmentation. The E-NeuroNet source code is available as open-source at: https://github.com/oberoigaurav/eneuronet.
