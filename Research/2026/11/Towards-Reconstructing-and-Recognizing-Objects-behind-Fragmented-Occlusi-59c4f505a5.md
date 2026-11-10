---
title: "Towards Reconstructing and Recognizing Objects behind Fragmented Occlusion using Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12624"
tags: ["去遮挡", "视频重建", "碎片遮挡"]
---

# Towards Reconstructing and Recognizing Objects behind Fragmented Occlusion using Video

提出视频序列联合配准与平均增强框架，在超过90%碎片遮挡下重建并分类物体。

[阅读原文](https://arxiv.org/abs/2611.12624)

## 内容

arXiv:2611.12624v1 Announce Type: new
Abstract: Perceiving objects through fragmented occlusions, such as foliage, is a natural capability of the human visual system but remains a fundamental challenge for computer vision. This work addresses the problem of object reconstruction, or de-occlusion, in the presence of high-density, fragmented occlusions. We propose a reconstruction framework that operates on a sequence of grayscale images of a moving object, acquired by a single camera, either stationary or in motion. The algorithm estimates the object's relative positions across frames by jointly registering the images and optimizing the alignment parameters to maximize the contrast of their average, referred to as the integrated image. This integrated image serves as the reconstructed representation of the object. Experimental evaluations on both synthetic and real video sequences demonstrate the feasibility of accurate reconstruction under occlusion densities exceeding 90%. The proposed approach is competitive with synthetic aperture techniques, which are limited to static objects and require complex camera setup with careful calibration. Furthermore, we show that the integrated image enables reliable object classification under severe occlusion when used as input to standard, off-the-shelf classifiers.
