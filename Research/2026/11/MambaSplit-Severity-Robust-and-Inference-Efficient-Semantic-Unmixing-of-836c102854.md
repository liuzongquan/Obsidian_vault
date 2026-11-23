---
title: "MambaSplit: Severity-Robust and Inference-Efficient Semantic Unmixing of Fluorescence Microscopy Image Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26703"
tags: ["MambaSplit", "荧光解混", "状态空间模型"]
---

# MambaSplit: Severity-Robust and Inference-Efficient Semantic Unmixing of Fluorescence Microscopy Image Data

提出MambaSplit，用分层状态空间编码器线性时间处理大图块，在15个数据集与混合比组合中11项RI-PSNR最优且快5.9倍。

[阅读原文](https://arxiv.org/abs/2611.26703)

## 内容

arXiv:2611.26703v1 Announce Type: cross
Abstract: The number of structures fluorescence microscopy can image in one sample is limited by how few fluorophores can be separated without significant spectral overlap. Semantic unmixing circumvents this limit by imaging two structures in one fluorescent channel and computationally separating the superimposed image into one image per structure. Because pixels rarely identify their structure, unmixing requires both local and long-range spatial context. The relative brightness of the two structures is unknown and can be very uneven, so predictions must remain accurate across mixing severities, from balanced mixtures to ones where a structure is barely visible. Existing methods either process small image patches or add context through auxiliary pathways that slow inference on large images. We present MambaSplit, a hierarchical state-space encoder with a convolutional decoder that captures context across large tiles in linear time and predicts both channels in one deterministic pass. MambaSplit trains either on computationally summed channel images with random mixing ratios, where a lightweight head estimates the unknown ratio and conditions the decoder on it, or on experimentally acquired superpositions. Across five datasets and nine mixing ratios, MambaSplit achieves the highest RI-PSNR, by up to 3.0 dB, in 11 of 15 dataset-severity combinations and ties in one more, while running 5.9x faster than the strongest baseline. On acquired superpositions, fine-tuning a model pretrained on summed inputs matches or exceeds all baselines. Ablations show that accuracy and robustness come mainly from the training recipe: large tiles, mixing ratios sampled across their full range (up to 11 dB over fixed-ratio training), and independently drawn channel crops (3.9 dB on BioSR). The state-space backbone makes large tiles affordable, enabling high-content screening and event-driven smart microscopy.
