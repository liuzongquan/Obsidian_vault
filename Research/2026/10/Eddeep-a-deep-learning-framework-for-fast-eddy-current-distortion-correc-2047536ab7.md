---
title: "Eddeep: a deep-learning framework for fast eddy-current distortion correction in diffusion MRI"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.26292"
tags: ["Eddeep", "涡流校正", "扩散MRI"]
---

# Eddeep: a deep-learning framework for fast eddy-current distortion correction in diffusion MRI

提出Eddeep两阶段深度学习框架，在物理约束畸变模型下单次前向完成扩散MRI涡流与头动校正。

[阅读原文](https://arxiv.org/abs/2607.26292)

## 内容

arXiv:2607.26292v2 Announce Type: replace
Abstract: Diffusion MRI (dMRI) relies on diffusion-weighted echo-planar imaging, which is highly susceptible to eddy-current-induced geometric distortions. These distortions vary across diffusion volumes according to gradient strength and direction, causing between-volume misalignment that can bias downstream microstructural analyses. Current state-of-the-art correction methods, such as FSL Eddy, achieve high-quality correction through iterative prediction-correction schemes but are computationally expensive. We propose Eddeep, a deep-learning framework for fast eddy-current distortion correction in dMRI. Eddeep decomposes the problem into two stages. First, a supervised image translation network standardises the appearance of diffusion-weighted and b=0 images, removing contrast differences that hinder reliable registration. Second, an unsupervised registration network estimates both eddy-current distortion and between-volume head motion parameters under a physics-constrained quadratic distortion model, enabling correction in a single forward pass. The method was trained on UK Biobank data and evaluated on both in-domain (UK Biobank) and out-of-domain (Memodyn) datasets. Across a range of complementary metrics, including between-volume jitter, diffusion kurtosis imaging residuals, signal irregularity, and mutual information, Eddeep achieved correction quality comparable to that of FSL Eddy while substantially reducing inference time. These results demonstrate that deep learning can provide accurate and efficient eddy-current distortion correction without relying on iterative optimisation, supporting the development of faster diffusion MRI processing pipelines for large-scale studies and clinical deployment. The code is available at: https://github.com/CIG-UCL/eddeep.
