---
title: "Learning Dual-Camera Smooth Zoom via Decoupled Geometric-Photometric Data Synthesis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34854"
tags: ["双摄平滑变焦", "ZoomGS v2", "视频插帧"]
---

# Learning Dual-Camera Smooth Zoom via Decoupled Geometric-Photometric Data Synthesis

提出解耦几何与光度合成的DCSZ数据生成框架ZoomGS v2及专用插帧网络ZoomFI。

[阅读原文](https://arxiv.org/abs/2610.34854)

## 内容

arXiv:2610.34854v1 Announce Type: new
Abstract: When zooming between dual cameras on smartphones, prominent discontinuities in both geometric perspective and color rendition inevitably degrade the visual experience of users. To address this issue, we introduce the dual-camera smooth zoom (DCSZ) task, aiming to synthesize continuous intermediate frames for fluid zooming. However, directly applying existing video frame interpolation (VFI) models to this task is severely hindered by substantial domain gaps and the practical intractability of capturing real-world continuous ground-truth. To this end, we propose a novel data synthesis framework to generate high-fidelity DCSZ training sequences, named ZoomGS v2. It explicitly decouples geometric and color transformations from 3D scene representation modeling, thereby enabling extensive data generation from easily accessible single-camera 3D scenes. Furthermore, we develop ZoomFI, a specialized VFI network tailored to the DCSZ task, which leverages complementary bidirectional warping for comprehensive dual-camera information fusion. Extensive experiments on test datasets captured using two mobile phones demonstrate that training with the constructed DCSZ data significantly improves the performance of various VFI models. Moreover, ZoomFI achieves state-of-the-art results in both quantitative metrics and visual quality. The datasets, code, and pretrained models are available at https://hitjunjief.github.io/DCSZ-v2
