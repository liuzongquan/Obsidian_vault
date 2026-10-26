---
title: "Hair Segmentation and Skin Characterization on Macroscopic Dermatological Images for Laser Treatment Parameterization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32609"
tags: ["YOLOv9", "毛发分割", "激光参数"]
---

# Hair Segmentation and Skin Characterization on Macroscopic Dermatological Images for Laser Treatment Parameterization

面向宏观皮肤图像统一毛发实例分割与肤色表征，分割mAP@50约0.80，用于激光治疗参数化。

[阅读原文](https://arxiv.org/abs/2610.32609)

## 内容

arXiv:2610.32609v1 Announce Type: new
Abstract: Current light-based devices, such as laser hair removal, intense pulsed light (IPL), vascular laser therapy, and dermatologic phototherapy, are widely used in clinical dermatology but rely heavily on subjective manual parameterization or uncalibrated point-based colorimeters. To overcome these limitations, this work presents a unified system for hair segmentation and skin characterization in macroscopic dermatological images. Unlike most existing literature that relies on dermoscopic datasets captured under highly controlled conditions, our approach is specifically designed for macroscopic images that replicate real clinical laser treatments. The proposed pipeline integrates a custom-trained variant of the YOLOv9 deep learning architecture for instance segmentation and classical image processing within a single workflow to extract objective skin and hair parameters such as phototype, hair density, color, and thickness. A color calibration stage using spectrophotometric measurements ensures accurate feature estimation regardless of illumination conditions. Experimental results show competitive segmentation metrics (mAP@50 $\approx$ 0.80) on a custom dataset featuring short, shaved hairs, typical of pre-treatment scenarios. These findings demonstrate the feasibility of the proposed pipeline in providing the objective, foundational skin and hair features required for future automated laser parameterization, paving the way for its extension to broader light-based medical therapies.
