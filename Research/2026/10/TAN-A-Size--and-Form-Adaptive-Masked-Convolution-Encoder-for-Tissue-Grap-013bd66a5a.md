---
title: "TAN: A Size- and Form-Adaptive Masked-Convolution Encoder for Tissue Graphs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23475"
tags: ["TAN", "组织图", "掩码卷积"]
---

# TAN: A Size- and Form-Adaptive Masked-Convolution Encoder for Tissue Graphs

提出0.41M参数的组织图编码器TAN，按原生形状处理超像素并对填充值不变，BACH上接近303M参数UNI。

[阅读原文](https://arxiv.org/abs/2610.23475)

## 内容

arXiv:2610.23475v1 Announce Type: new
Abstract: Tissue graphs represent histology images as graphs over tissue-conforming superpixels, which keeps homogeneous tissue regions intact instead of cutting them into rectangular patches. To embed superpixels, current encoders crop them to bounding boxes and then pad, resize, or mask them, so background or fill values can leak into the node features. This matters in practice, and especially in medical imaging, where a prediction should depend on the tissue and not on an arbitrary preprocessing choice: on BACH, changing only the fill of the masked region shifts the accuracy of frozen encoders by up to 6 percentage points, larger than the differences among the four best encoders under mean fill, and the preferred fill differs between datasets, so it cannot be fixed once and for all. We present TAN (Tissue-Aware Network), a compact convolutional encoder (0.41M parameters) that processes each superpixel at its native shape and extent and excludes background from every operation, which makes its embeddings exactly invariant to the fill by construction. Under identical masks and an identical graph classifier, TAN's accuracy on BACH is not significantly different from that of the 303M-parameter foundation model UNI (81.1% vs. 80.7-82.6%, depending on the fill), with ~740x fewer parameters, ~1,190x fewer FLOPs, and no pretraining. On BRACS, TAN is close to a ResNet18 trained under the same protocol and trails the histopathology foundation models. An ablation with TAN's architecture but standard processing of fill-padded crops shows that masking keeps accuracy similar (nominally higher on BACH, lower on BRACS, within noise) at less than half the FLOPs.
