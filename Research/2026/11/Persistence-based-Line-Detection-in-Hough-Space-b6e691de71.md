---
title: "Persistence-based Line Detection in Hough Space"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2504.16114"
tags: ["Hough变换", "持续同调", "直线检测"]
---

# Persistence-based Line Detection in Hough Space

用持续同调替代阈值投票在Hough空间检测峰值，合成数据上显著优于原方法且更鲁棒。

[阅读原文](https://arxiv.org/abs/2504.16114)

## 内容

arXiv:2504.16114v3 Announce Type: replace
Abstract: The Hough transform is a popular and classical technique in computer vision for the detection of lines (or more general objects). It maps a pixel into a dual space -- the Hough space: each pixel is mapped to the set of lines through this pixel, which forms a curve in Hough space. The detection of lines then becomes a voting process to find those lines that received many votes by pixels. However, this voting is done by thresholding, which is susceptible to noise and other artifacts. In this work, we present an alternative voting technique to detect peaks in the Hough space based on persistent homology, which very naturally addresses limitations of simple thresholding. Experiments on synthetic data show that our method significantly outperforms the original method, while also demonstrating enhanced robustness. This work seeks to inspire future research in two key directions. First, we highlight the untapped potential of Topological Data Analysis techniques and advocate for their broader integration into existing methods, including well-established ones. Secondly, we initiate a discussion on the mathematical stability of the Hough transform, encouraging exploration of mathematically grounded improvements to enhance its robustness.
