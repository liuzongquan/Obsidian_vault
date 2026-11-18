---
title: "Unsupervised Multi-modal Medical Image Registration via Invertible Translation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22152"
tags: ["多模态配准", "可逆网络", "INNReg"]
---

# Unsupervised Multi-modal Medical Image Registration via Invertible Translation

提出INNReg，用可逆神经网络做模态转换再配准，并设计基于归一化互信息的障碍损失提升医学配准精度。

[阅读原文](https://arxiv.org/abs/2611.22152)

## 内容

arXiv:2611.22152v1 Announce Type: new
Abstract: In medical imaging, the alignment of multi-modal images plays a critical role in providing comprehensive information for image-guided therapies. Despite its importance, multi-modal image registration poses significant challenges due to the complex and often unknown spatial relationships between different image modalities. To address this, we introduce a novel unsupervised translation-based multi-modal registration method, termed Invertible Neural Network-based Registration (INNReg). INNReg consists of an image-to-image translation network that converts multi-modal images into mono-modal counterparts and a registration network that uses the translated mono-modal images to align the multi-modal images. Specifically, to ensure the preservation of geometric consistency after image translation, we introduce an Invertible Neural Network (INN) that leverages a dynamic depthwise convolution-based local attention mechanism. Additionally, we design a novel barrier loss function based on Normalized Mutual Information to impose constraints on the registration network, which enhances the registration accuracy. The superior performance of INNReg is demonstrated through experiments on two public multi-modal medical image datasets, including MRI T1/T2 and MRI/CT pairs. The code is available at https://github.com/MeggieGuo/INNReg
