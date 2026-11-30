---
title: "Learning Video Exposure Correction:Large-Scale Real-World Dataset and Method"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36853"
tags: ["视频曝光校正", "双相机数据集", "Retinex"]
---

# Learning Video Exposure Correction:Large-Scale Real-World Dataset and Method

发布3.6万对齐帧的真实视频曝光校正数据集，并提出双流Retinex框架抑制闪烁并保持时序一致。

[阅读原文](https://arxiv.org/abs/2611.36853)

## 内容

arXiv:2611.36853v1 Announce Type: new
Abstract: Exposure correction aims to enhance visual data degraded by improper exposures, thereby improving perceptual quality. While substantial progress has been achieved in single-image exposure correction, its extension to videos remains largely underexplored. Applying frame-wise correction methods to videos often results in flickering artifacts and degraded visual coherence. Progress in video exposure correction has also been hindered by the lack of a large-scale paired benchmark. To address this limitation, we introduce a real-world paired video exposure correction dataset that covers both underexposed and overexposed dynamic scenes. The dataset comprises 36K spatially aligned frame pairs acquired using a dual-camera acquisition system equipped with a beam splitter, which enables synchronized recording of ill-exposed and well-exposed videos. Based on this dataset, we develop an end-to-end dual-stream Retinex framework that jointly handles underexposure and overexposure through exposure-aware temporal modeling. To mitigate exposure-induced interference during temporal alignment, our framework aggregates the amplitude spectra of neighboring frames into a shared exposure representation while retaining phase-derived structural information for cross-frame correspondence. The framework further reinterprets residual inter-frame discrepancies as pseudo-gradient cues for inverted attention, enabling temporal fusion to preserve complementary information while suppressing unreliable content. Finally, a learned restoration module combines the disentangled reflectance and dual-stream illumination components to produce temporally consistent exposure-corrected frames. The extensive experiments based on various evaluations and user studies demonstrate the significance of our dataset and the effectiveness of our method. Our dataset and code are available at https://github.com/zhangisland/VECNetPlus/.
