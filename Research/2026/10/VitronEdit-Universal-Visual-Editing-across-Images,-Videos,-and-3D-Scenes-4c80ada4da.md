---
title: "VitronEdit: Universal Visual Editing across Images, Videos, and 3D Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27049"
tags: ["VitronEdit", "统一视觉编辑", "3D场景编辑"]
---

# VitronEdit: Universal Visual Editing across Images, Videos, and 3D Scenes

提出统一图像、视频与3D场景编辑框架VitronEdit，几何感知后训练仅施于3D样本却同时提升图像与视频编辑。

[阅读原文](https://arxiv.org/abs/2610.27049)

## 内容

arXiv:2610.27049v1 Announce Type: new
Abstract: Recent advances in unified visual editing have begun to consolidate image and video editing within a single model, while 3D scene editing remains largely separate and constrained by scarce paired training data. Given the rich image and video editing supervision now available and the common editing semantics shared across modalities, a natural question is whether this knowledge can be transferred to data-scarce 3D editing. We present VitronEdit, a universal framework for image, video, and 3D scene editing. VitronEdit adopts a shared sequence representation and progressive multimodal training to transfer editing knowledge across modalities. We further introduce geometry-aware post-training, which leverages a pretrained geometry reconstruction model to provide depth and camera-pose supervision. Surprisingly, applying geometric supervision only to 3D samples yields the best overall performance, while image and video editing also improve despite receiving no direct geometric supervision, suggesting that geometric regularization transfers through the shared backbone. Our analysis further shows that image and video training mainly transfers editing semantics to 3D, whereas 3D supervision primarily improves multi-view consistency. The project page: https://vitron-llm.github.io/VitronEdit/.
