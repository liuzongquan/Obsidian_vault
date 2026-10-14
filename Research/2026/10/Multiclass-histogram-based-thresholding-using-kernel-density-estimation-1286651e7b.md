---
title: "Multiclass histogram-based thresholding using kernel density estimation and scale-space representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2202.04785"
tags: ["核密度估计", "多类阈值分割", "尺度空间"]
---

# Multiclass histogram-based thresholding using kernel density estimation and scale-space representations

用核密度估计与尺度空间表示实现直方图多类阈值分割，孔隙率误差4%内。

[阅读原文](https://arxiv.org/abs/2202.04785)

## 内容

arXiv:2202.04785v2 Announce Type: replace-cross
Abstract: We present a method for multiclass thresholding of histograms whose modes may overlap so strongly that they merge into a unimodal distribution. The histogram is approximated by a nonparametric kernel density (KD) estimate, a mixture of Gaussians with one component per bin and a common bandwidth, whose parameters are determined by Expectation-Maximization (EM) iterations. Because the estimate is a Gaussian mixture, the semigroup property of Gaussian convolution yields its scale-space representation in closed form, at bandwidths both larger and smaller than the fitted one. The algorithm increases or decreases the bandwidth until the number of local minima of the estimate equals the number of requested classes minus one, and returns the positions of those minima as the threshold values. We validate the method on synthetic histograms with known thresholds, and we apply it to the histogram of X-ray computed tomography images of a natural porous sample in which the three phases strongly overlap. The porosity computed from the resulting segmentation agrees with the direct experimental measurement to within 4%, whereas K-means clustering misestimates it by 52%.
