---
title: "Reliability-Guided Vision-Language Decoding with Text-Aware Skip Refinement for Medical Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28118"
tags: ["RELiF", "医学图像分割", "视觉语言"]
---

# Reliability-Guided Vision-Language Decoding with Text-Aware Skip Refinement for Medical Image Segmentation

论文提出可靠性引导解码的视觉语言框架 RELiF，用于 X 光、CT 与内镜图像分割，并输出与预测难度相关的不确定性。

[阅读原文](https://arxiv.org/abs/2610.28118)

## 内容

arXiv:2610.28118v2 Announce Type: replace
Abstract: Medical image segmentation remains challenging when targets exhibit limited visual distinction, irregular structure, or substantial variation across imaging modalities. Medical text can reduce this ambiguity, but indiscriminate fusion may introduce unreliable guidance. We present RELiF, a vision--language framework that integrates text through reliability-guided decoding. Its Reliability-guided Fusion Gate (RFG) adaptively controls cross-modal updates, while the Text-guided Skip Refinement Adapter (TSRA) refines high-resolution features using text guidance. RELiF is evaluated on radiographic, CT, and endoscopic segmentation tasks, where it shows competitive performance across diverse imaging characteristics and target appearances. Additional analyses examine efficiency and stability. The complementary uncertainty representation derived from the reliability response also shows an association with prediction difficulty, with higher uncertainty values occurring more frequently in pixels associated with segmentation errors. Code: https://github.com/SeivanTalaie/RELiF.
