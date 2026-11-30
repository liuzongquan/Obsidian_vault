---
title: "LiteCalib: Fast, Model-Agnostic Single-View Camera Calibration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36291"
tags: ["LiteCalib", "相机标定", "稀疏表示"]
---

# LiteCalib: Fast, Model-Agnostic Single-View Camera Calibration

LiteCalib仅预测稀疏中间表示做单视图相机标定，并发布CommonsPano数据集，速度与精度优于前法。

[阅读原文](https://arxiv.org/abs/2611.36291)

## 内容

arXiv:2611.36291v1 Announce Type: new
Abstract: Recent learning-based methods for single-image camera calibration rely on predicting dense per-pixel fields as an intermediate representation, which can be used to fit the parameters of a specific model. In this paper we show that predicting only a sparse intermediate representation is sufficient and makes it possible to design a significantly faster method while retaining accuracy. Beyond focusing on speed we scale up the training data by utilizing existing datasets as well as collecting a new CommonsPano dataset of 9 891 publicly available panoramas with permissive licenses. We perform an extensive evaluation in terms of direct camera calibration accuracy and performance in downstream 3D vision tasks such as relative pose estimation, SfM, and 3D reconstruction. The evaluation shows that our method is both significantly faster and more accurate compared to the previous state of the art. Code and dataset are available at: https://kocurvik.github.io/litecalib
