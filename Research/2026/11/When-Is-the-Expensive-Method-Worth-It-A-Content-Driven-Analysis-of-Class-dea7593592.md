---
title: "When Is the Expensive Method Worth It? A Content-Driven Analysis of Classical Bayer Demosaicing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 62
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20854"
tags: ["去马赛克", "边缘感知插值", "决策树"]
---

# When Is the Expensive Method Worth It? A Content-Driven Analysis of Classical Bayer Demosaicing

在80张基准图分析边缘感知去马赛克增益，发现31%图像上廉价方法即可打平或更优。

[阅读原文](https://arxiv.org/abs/2611.20854)

## 内容

arXiv:2611.20854v1 Announce Type: new
Abstract: Demosaicing reconstructs a full-colour image from a single-sensor colour-filter-array (CFA) mosaic, where only one colour is measured per pixel. Classical methods make different assumptions about images, from simple averaging to directional edge-aware interpolation, and the directional methods cost markedly more compute. We ask a practical question that a per-image quality ranking does not answer: for a given image, is the expensive directional method worth its cost? Using a controlled simulate-reconstruct pipeline on 80 benchmark images from four public datasets (Kodak, McMaster, BSD100, Urban100), six classical methods, and image-content descriptors fixed before any results were seen, we show that the quality gain of the edge-aware method (Menon 2007) over the best cheap linear method is not constant. It ranges from $-6.6$ to $+6.8$ dB, and on 31% of images it is zero or negative, meaning a cheap method matches or beats the expensive one. The gain is also predictable from content: it correlates with mean image saturation at $r=-0.86$ ($p<10^{-6}$). We then build an interpretable depth-2 decision tree that recommends the best cheap method from image descriptors, beating an always-pick-the-most-common baseline by 20.0 percentage points under leave-one-image-out validation. The analysis uses no deep learning, and every step can be inspected.
