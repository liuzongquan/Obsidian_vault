---
title: "Limits of local curvature for constructing search subspaces in segmentation models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25822"
tags: ["局部曲率", "分割模型", "搜索子空间"]
---

# Limits of local curvature for constructing search subspaces in segmentation models

研究分割模型中局部曲率子空间对有限步后梯度场变化的表征能力，并给出评估建议。

[阅读原文](https://arxiv.org/abs/2611.25822)

## 内容

arXiv:2611.25822v1 Announce Type: new
Abstract: We examine how well subspaces constructed from local curvature represent the change in the gradient update field after a finite step in semantic segmentation models. The local response is the action of the curvature operator on the actual input displacement. In a study of 50 images and two models, we measure the ratio of the loss increase attained in a fixed subspace to that attained in the full space. This ratio decreases as the search radius increases. On ten images from the same sample, we compare the one-dimensional subspace spanned by the initial gradient with two rank-16 subspaces for both models. The two equal-rank subspaces are assessed at the same initial states, using the same actual steps and measured vectors. Adding generalised Gauss-Newton directions to the initial gradient reduces the mean relative error in representing the field change from 0.922 to 0.874 for the first model and from 0.819 to 0.763 for the second. At the same rank, including the response direction for the initial gradient nearly eliminates the error in representing the local response. The mean error in representing the field change does not decrease. A decomposition with fixed pixel weights shows that the finite-step remainder is comparable in norm to the field change and makes the largest diagonal contribution to the squared projection error of the field after the step. Evaluation of a search subspace should measure how accurately it represents the field change and the local response.
