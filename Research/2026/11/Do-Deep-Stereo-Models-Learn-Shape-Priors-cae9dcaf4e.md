---
title: "Do Deep Stereo Models Learn Shape Priors?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25113"
tags: ["立体匹配", "形状先验", "边界定位"]
---

# Do Deep Stereo Models Learn Shape Priors?

构建受约束形状的合成双目数据集，发现先进立体模型仍存在系统性边界误差，并提出生成式模型改进。

[阅读原文](https://arxiv.org/abs/2611.25113)

## 内容

arXiv:2611.25113v1 Announce Type: new
Abstract: Localizing object boundaries is important for embodied visual systems, since small boundary errors can change the inferred geometry of physical surfaces. We study whether deep stereo models produce boundaries consistent with simple shape priors when local image and disparity cues are weak. We create a synthetic stereo dataset consisting of objects drawn from a highly constrained family of shapes, with randomized depth, slant, color and texture. Despite the simplicity of this shape space, we find that several state-of-the-art stereo models retain systematic boundary errors, even when finetuned or trained from scratch on the dataset. We then introduce a simple generative stereo model that jointly predicts disparity and a distance field representing object boundaries. The model improves boundary localization and produces contours that adhere more closely to the underlying shape space. These results expose limitations in the boundary predictions of current stereo architectures when local evidence is weak, and motivate further study of whether generative models can better combine regional grouping evidence with global geometric structure.
