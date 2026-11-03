---
title: "Efficient Image Denoising on Smartphone GPUs: Mobile AI 2026 Challenge Report"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00974"
tags: ["图像去噪", "移动GPU", "挑战赛"]
---

# Efficient Image Denoising on Smartphone GPUs: Mobile AI 2026 Challenge Report

Mobile AI 2026挑战赛设计手机GPU全高清去噪方案，顶级方案100ms内PSNR超37dB。

[阅读原文](https://arxiv.org/abs/2611.00974)

## 内容

arXiv:2611.00974v1 Announce Type: cross
Abstract: Image denoising is a fundamental problem in mobile photography. Despite a large number of solutions proposed for this task, the majority of them are trained on synthetically produced noisy images, and are additionally too computationally heavy for processing full-resolution images on mobile devices. This creates a need for efficient deep learning-based models that are not only performant but can also be deployed on constrained mobile hardware. In this Mobile AI challenge, we address this problem and propose the participants to design fast solutions that can denoise Full HD resolution photos while running on popular smartphone GPUs from Qualcomm and Arm. For this, the participants were provided with a large-scale dataset consisting of noisy-clean image pairs captured in the wild. The runtime of all models was evaluated on the Snapdragon 8 Elite Gen 5 and Dimensity 9500 chipsets with the Adreno and Mali GPUs, respectively. Top solutions proposed in this challenge are able to perform high-quality image denoising under 100 milliseconds on both platforms while reaching a PSNR score of over 37 dB. A comprehensive description of the models developed in the challenge is provided in this paper.
