---
title: "Reliability-Guided Vision-Language Decoding with Text-Aware Skip Refinement for Medical Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28118"
tags: ["RELiF", "医学分割", "视觉语言"]
---

# Reliability-Guided Vision-Language Decoding with Text-Aware Skip Refinement for Medical Image Segmentation

RELiF用可靠性门控与文本引导跳连细化进行医学图像分割，并分析不确定性。

[阅读原文](https://arxiv.org/abs/2610.28118)

## 内容

arXiv:2610.28118v1 Announce Type: new
Abstract: Medical image segmentation remains challenging when targets exhibit limited visual distinction, irregular structure, or substantial variation across imaging modalities. Medical text can reduce this ambiguity, but indiscriminate fusion may introduce unreliable guidance. We present RELiF, a vision--language framework that integrates text through reliability-guided decoding. Its Reliability-guided Fusion Gate (RFG) adaptively controls cross-modal updates, while the Text-guided Skip Refinement Adapter (TSRA) refines high-resolution features using text guidance. RELiF is evaluated on radiographic, CT, and endoscopic segmentation tasks, where it shows competitive performance across diverse imaging characteristics and target appearances. Additional analyses examine efficiency and stability. The complementary uncertainty representation derived from the reliability response also shows an association with prediction difficulty, with higher uncertainty values occurring more frequently in pixels associated with segmentation errors. Code: https://github.com/SeivanTalaie/RELiF.
