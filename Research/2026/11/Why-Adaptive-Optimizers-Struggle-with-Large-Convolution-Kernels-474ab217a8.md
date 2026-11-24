---
title: "Why Adaptive Optimizers Struggle with Large Convolution Kernels"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29232"
tags: ["DCT-Rep", "大卷积核", "Adam"]
---

# Why Adaptive Optimizers Struggle with Large Convolution Kernels

指出Adam对大卷积核存在均值放大问题使学习率需按1/k²下降，提出在DCT系数上训练，ConvNeXt-T提升0.79% top-1。

[阅读原文](https://arxiv.org/abs/2611.29232)

## 内容

arXiv:2611.29232v1 Announce Type: new
Abstract: Large convolution kernels enlarge the receptive fields of ConvNets at a modest computational cost, but they are notoriously difficult to train. Existing large-kernel networks therefore rely on costly training techniques, such as parallel small-kernel branches with batch normalization. In this paper, we trace this difficulty to adaptive optimizers such as Adam, which normalize the update of every weight separately. Since input features rarely average to zero, all weights of a kernel share a common gradient, and these optimizers move the mean of a $k\times k$ kernel $k$ times as far as a single parameter. We find this mean amplification in widely used ConvNets and vision transformers, and show that it can force the maximal learning rate to fall as $1/k^2$. We further prove that the basis of the discrete cosine transform (DCT) isolates the mean and is the only orthonormal basis that diagonalizes every stationary gradient statistic with mirrored boundaries. We therefore train large kernels through their DCT coefficients and convert them back after training. The resulting method, DCT-Rep, requires only a few lines of code and adds no parameters, no inference cost and negligible training overhead. Extensive experiments on image classification, object detection, semantic segmentation and image restoration show that DCT-Rep consistently improves large-kernel ConvNets and vision transformers, by $+0.79\%$ top-1 accuracy for a large-kernel ConvNeXt-T and $+0.43\%$ for ViT-S/16 on ImageNet-1K, $+1.4$ box AP on COCO, $+1.2$ mIoU on ADE20K and up to $+0.4$ dB on image deblurring, where the gain grows with the kernel size.
