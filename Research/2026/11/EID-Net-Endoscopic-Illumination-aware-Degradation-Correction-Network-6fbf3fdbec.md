---
title: "EID-Net: Endoscopic Illumination-aware Degradation Correction Network"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28198"
tags: ["EID-Net", "内窥镜", "光照校正"]
---

# EID-Net: Endoscopic Illumination-aware Degradation Correction Network

提出EID-Net，显式提取内窥镜退化先验并以光照调制转置注意力聚合特征，多个内窥镜数据集上优于现有方法。

[阅读原文](https://arxiv.org/abs/2611.28198)

## 内容

arXiv:2611.28198v1 Announce Type: cross
Abstract: Endoscopic images captured under complex illumination conditions often suffer from spatially non-uniform exposure degradation, including local under-exposure, over-exposure, and illumination-induced color variation. These degradations are usually entangled with tissue structures, making it challenging for general-purpose low-light enhancement and image restoration methods to improve visibility while preserving local structural and chromatic cues. In this paper, we propose EID-Net, an endoscopic illumination-aware degradation correction network for structure-preserving endoscopic illumination correction. Rather than treating illumination correction as a global intensity adjustment, EID-Net explicitly extracts an endoscopy-oriented degradation prior from the input image to characterize illumination-related variations in a unified representation. This prior is then introduced into the decoder through an illumination-modulated transposed attention mechanism, where it adaptively guides feature aggregation by modulating the key-value feature subspace. Extensive experiments on CEC, Endo4IE, EndoVis17, and EndoVis18 datasets demonstrate that EID-Net performs favorably against recent endoscopic enhancement and general image restoration methods. The code is available at https://github.com/JUNZHIlius/EID-Net.
