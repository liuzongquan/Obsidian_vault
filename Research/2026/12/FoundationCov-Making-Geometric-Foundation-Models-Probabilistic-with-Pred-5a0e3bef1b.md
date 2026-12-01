---
title: "FoundationCov: Making Geometric Foundation Models Probabilistic with Predictive Covariances"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39478"
tags: ["FdnCov", "几何基础模型", "协方差预测"]
---

# FoundationCov: Making Geometric Foundation Models Probabilistic with Predictive Covariances

提出FdnCov为前馈几何基础模型联合预测逐像素深度不确定性和6DoF位姿协方差，提升下游多视图重建。

[阅读原文](https://arxiv.org/abs/2611.39478)

## 内容

arXiv:2611.39478v1 Announce Type: new
Abstract: Feed-forward geometric foundation models demonstrate remarkable capabilities in recovering 3D scene geometry and camera poses from a sequence of images. However, despite their impressive accuracy, these models typically provide deterministic predictions with limited characterization of their uncertainty, making it difficult to reliably incorporate their outputs into downstream geometric estimation and sensor fusion pipelines. In this work, we introduce FoundationCov, a general covariance prediction framework for feed-forward geometric foundation models that jointly estimates dense pixelwise depth uncertainty, full 6-DoF relative pose covariance, and camera intrinsics covariance. Extensive experiments demonstrate that FoundationCov produces covariances that reflect the observed errors on unseen datasets without test-time calibration and improves downstream performance in uncertainty-aware multi-view reconstruction and visual-inertial estimation. Our work takes a step toward transforming feed-forward geometric foundation models from standalone reconstruction systems into probabilistic measurement providers for downstream 3D perception and estimation. Our code and model checkpoints will be publicly available.
