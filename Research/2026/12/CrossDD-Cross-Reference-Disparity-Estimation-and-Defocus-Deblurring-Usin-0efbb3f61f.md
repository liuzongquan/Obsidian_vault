---
title: "CrossDD: Cross-Reference Disparity Estimation and Defocus Deblurring Using Dual-Pixel Sensor"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39264"
tags: ["CrossDD", "双像素", "去模糊"]
---

# CrossDD: Cross-Reference Disparity Estimation and Defocus Deblurring Using Dual-Pixel Sensor

提出CrossDD统一网络联合双像素视差估计与散焦去模糊，通过交叉参考精化模块双向交互，在合成与真实数据上达SOTA。

[阅读原文](https://arxiv.org/abs/2611.39264)

## 内容

arXiv:2611.39264v1 Announce Type: new
Abstract: Dual-Pixel (DP) sensors provide two sub-aperture views in a single capture, offering tiny-baseline stereo disparities for geometry estimation and dual-view defocus observations for image restoration. This property makes DP sensing attractive for disparity estimation and defocus deblurring. Although these two tasks are complementary, i.e., a DP disparity map provides blur-amount cues for deblurring and a deblurred image provides sharp object boundaries for disparity edges, existing studies rarely address these tasks jointly. In this paper, we propose CrossDD, a unified network architecture for joint DP disparity estimation and defocus deblurring. Built on a recurrent DP disparity estimation backbone, CrossDD introduces a Cross-Reference Refinement (CRR) module after each recurrent update. At every iteration, the CRR module refines the current disparity and image in a cross-reference manner, where the disparity is utilized as the guide for refining the image and vice versa, enabling bidirectional interaction between disparity estimation and defocus deblurring throughout the recurrent process. Since existing real-world DP image datasets provide geometric ground truths in the form of depth maps, we convert them to disparity maps by estimating a blur scale parameter, effectively repurposing the dataset for our joint task. Experimental results on both synthetic and real-world datasets demonstrate that our proposed CrossDD achieves state-of-the-art performance in both disparity estimation and defocus deblurring.
