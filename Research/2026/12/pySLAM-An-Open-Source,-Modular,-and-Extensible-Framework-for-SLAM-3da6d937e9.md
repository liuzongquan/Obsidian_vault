---
title: "pySLAM: An Open-Source, Modular, and Extensible Framework for SLAM"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2502.11955"
tags: ["pySLAM", "视觉SLAM", "开源框架"]
---

# pySLAM: An Open-Source, Modular, and Extensible Framework for SLAM

开源模块化视觉SLAM框架，支持多相机模型、学习特征与3D重建模型接口。

[阅读原文](https://arxiv.org/abs/2502.11955)

## 内容

arXiv:2502.11955v4 Announce Type: replace-cross
Abstract: pySLAM is an open-source framework for Visual SLAM that supports monocular, stereo, and RGB-D cameras. The framework integrates a broad range of classical and learning-based local features, multiple loop closure strategies, depth prediction models, semantic segmentation and mapping, a volumetric reconstruction pipeline, and a unified interface to feed-forward multi-view 3D reconstruction models. Multiple camera models are supported. Its sparse SLAM core is implemented in both Python and C++, which lets users trade flexibility for speed without changing the rest of the pipeline. A unified dataset interface, automated evaluation scripts, and a regression test suite support reproducible experiments across more than fifteen dataset types. Designed for both beginners and experienced researchers, pySLAM emphasizes rapid prototyping, extensibility, and reproducibility, and encourages research that bridges traditional and deep learning-based approaches. This document presents the architecture of the framework, its main components, and the tools it provides for evaluation and testing.
