---
title: "Graded convolutional networks: scale invariance without the scale and robustness to unknown blur"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09878"
tags: ["Graded CNN", "尺度不变", "模糊鲁棒"]
---

# Graded convolutional networks: scale invariance without the scale and robustness to unknown blur

提出基于jet收缩的分级卷积网络，两像素模糊下MNIST保持88.4%准确率。

[阅读原文](https://arxiv.org/abs/2611.09878)

## 内容

arXiv:2611.09878v1 Announce Type: new
Abstract: The Gaussian jet of an image is a graded vector space: a dilation by $\lambda$ multiplies derivatives of order $k$ by $\lambda^{-k}$. Local graded convolutions are exactly homogeneous differential operators, and a local feature is dilation-invariant if and only if it factors through the scale-normalized jet or, without the scale, through the retraction onto the weighted sphere of the grading. Under unknown Gaussian blur the retraction changes only by a change of scale, whereas the scale-normalized jet acquires a grading factor that no radial normalization removes. At the zero jet the retraction separates image families that radial normalizations and continuous classifiers cannot. Networks built on the retraction are universal for invariant features. On MNIST such a network keeps 88.4% accuracy under a two-pixel blur, against 66.2% for the same network on scale-normalized derivatives; in Lindeberg's Gaussian derivative network the retraction raises accuracy at that blur from 91.5% to 95.1%.
