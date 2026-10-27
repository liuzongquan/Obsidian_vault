---
title: "Patch-level Gaze Distribution Prediction for Gaze Following"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2211.11062"
tags: ["PDP", "视线跟随", "patch分布"]
---

# Patch-level Gaze Distribution Prediction for Gaze Following

用patch级视线分布预测替代进出画二分类支路，缓解像素级MSE对单一标注的过约束。

[阅读原文](https://arxiv.org/abs/2211.11062)

## 内容

arXiv:2211.11062v2 Announce Type: replace
Abstract: Gaze following aims to predict where a person is looking in a scene, by predicting the target location, or indicating that the target is located outside the image. Recent works detect the gaze target by training a heatmap regression task with a pixel-wise mean-square error (MSE) loss, while formulating the in/out prediction task as a binary classification task. This training formulation puts a strict, pixel-level constraint in higher resolution on the single annotation available in training, and does not consider annotation variance and the correlation between the two subtasks. To address these issues, we introduce the patch distribution prediction (PDP) method. We replace the in/out prediction branch in previous models with the PDP branch, by predicting a patch-level gaze distribution that also considers the outside cases. Experiments show that our model regularizes the MSE loss by predicting better heatmap distributions on images with larger annotation variances, meanwhile bridging the gap between the target prediction and in/out prediction subtasks, showing a significant improvement in performance on both subtasks on public gaze following datasets. Code is available at: https://github.com/qiaomu-miao/gazefollowing\_pdp
