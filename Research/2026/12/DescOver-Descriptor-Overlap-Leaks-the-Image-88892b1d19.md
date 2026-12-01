---
title: "DescOver: Descriptor Overlap Leaks the Image"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39084"
tags: ["DescOver", "描述子泄露", "图像反演"]
---

# DescOver: Descriptor Overlap Leaks the Image

研究几何混淆极限，证明现代学习描述子可被集合Transformer联合反推关键点位置并重建可识别图像。

[阅读原文](https://arxiv.org/abs/2611.39084)

## 内容

arXiv:2611.39084v1 Announce Type: new
Abstract: Recognizable image content can be reconstructed from keypoint positions and descriptors of local features. This creates potential privacy risks when transmitting such data, e.g., in cloud-based visual localization. Obfuscation schemes aim to prevent these inversion attacks while retaining utility for tasks such as camera pose estimation. In this paper, we study the limiting case of geometric obfuscation, where all keypoint positions are discarded. Most modern learned descriptors are typically upright, i.e., computed without rotating image regions to per-keypoint orientations, and for these we show that keypoint positions can be recovered from the descriptors alone, enabling image inversion. Our key observation is that neighboring descriptors describe overlapping image regions in a common image frame, so their shared content reveals where their keypoints are relative to each other, not only which keypoints are neighbors. A set transformer trained on public images exploits this shared content to jointly predict all keypoint positions. We recover keypoint positions for five learned feature extractors, and the trained solvers also work on image domains unseen during training. Recovery also persists in several tested settings after training on subsampled or quantized descriptors. These results expose a limit of geometric obfuscation: for the descriptors studied, recognizable image content can be reconstructed even with all keypoint positions discarded.
