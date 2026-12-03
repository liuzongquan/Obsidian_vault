---
title: "Deep Learning-Based Quantification of Visible Glass Beads in Pavement Markings"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 62
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02694"
tags: ["玻璃微珠", "路面标线", "U-Net计数"]
---

# Deep Learning-Based Quantification of Visible Glass Beads in Pavement Markings

论文用深度学习从手机近景图像量化路面标线可见玻璃微珠覆盖率与分布，U-Net+EfficientNet-B4达0.884 Dice系数。

[阅读原文](https://arxiv.org/abs/2612.02694)

## 内容

arXiv:2612.02694v1 Announce Type: new
Abstract: Retroreflectivity is the primary performance measure used to assess the nighttime visibility of pavement markings. Although glass beads provide retroreflectivity, conventional retroreflectivity measurements do not directly quantify bead coverage or distribution. Direct bead quantification can help identify application deficiencies in newly installed markings and provide a low-cost means of monitoring bead loss during service, particularly for agencies with limited access to retroreflectometers. This study develops and evaluates a deep learning-based method for quantifying visible glass bead coverage, count, and spatial distribution using close-range smartphone images. A dataset comprising 1,181 image patches ($512 \times 512$ pixels) with 26,814 manually annotated beads was developed from roadway markings, airfield markings, and laboratory specimens. Data partitioning was performed at the parent-image level to prevent data leakage. Six conventional image analysis methods and 21 encoder-decoder configurations were evaluated alongside different loss functions and instance segmentation models. Deep learning substantially outperformed conventional methods, while segmentation accuracy varied little among encoder-decoder configurations. U-Net with an EfficientNet-B4 encoder achieved a Dice coefficient of 0.884. Watershed-based separation of touching beads reduced the mean absolute counting error from 2.85 to 1.68 beads per patch, approaching that of the larger Mask2Former model (1.59). Field application at seven Minnesota sites revealed nonuniform transverse bead coverage, with five sites exhibiting lower coverage near marking edges. Laboratory measurements showed progressive reductions in bead coverage over 3,000 cycles of pneumatic tire loading. Offline desktop and Android applications were developed to support construction quality assessment and condition monitoring of pavement markings.
