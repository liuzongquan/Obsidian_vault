---
title: "Depth Completion as In-Context Tabular Regression"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38013"
tags: ["TabDepth", "深度补全", "表格回归"]
---

# Depth Completion as In-Context Tabular Regression

提出TabDepth，把深度补全当作上下文表格回归，无需补全专用训练，NYUv2 500点RMSE 0.117米。

[阅读原文](https://arxiv.org/abs/2611.38013)

## 内容

arXiv:2611.38013v1 Announce Type: new
Abstract: Depth completion predicts a dense depth map from an image and a few depth measurements, and current zero-shot methods train dedicated networks for it on hundreds of thousands of images. We ask whether this training is necessary, and cast depth completion as in-context tabular regression. A tabular foundation model, trained only on synthetic tables, then predicts the depth of every pixel with no parameter updates. Our method, TabDepth, needs no completion-specific training. Using only pixel position, colour, and self-supervised image features, so that no component has seen depth, it reaches an RMSE of 0.117 m on NYUv2 from 500 measurements, close to the zero-shot completion network OMNI-DC (0.111 m) and well ahead of classical regressors given the same inputs (0.168 m). When we also give it the output of an off-the-shelf monocular depth network, TabDepth outperforms OMNI-DC on NYUv2, VOID, and all 20 synthetic-pattern settings on four unseen datasets, and it handles depth super-resolution and missing regions without any change. An analysis of when the approach works shows that accuracy depends on how well the measurements cover the scene and whether they agree with it, which explains why OMNI-DC remains more accurate on real LiDAR and structure-from-motion inputs.
