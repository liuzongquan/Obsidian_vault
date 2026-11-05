---
title: "Dual Flow: Joint Image-Measurement Flow for Inverse Problems"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05843"
tags: ["Dual Flow", "逆问题", "联合流模型"]
---

# Dual Flow: Joint Image-Measurement Flow for Inverse Problems

提出Dual Flow联合建模图像与测量域流，保证结果满足前向模型，逆问题重建指标与感知质量达SOTA。

[阅读原文](https://arxiv.org/abs/2611.05843)

## 内容

arXiv:2611.05843v1 Announce Type: cross
Abstract: Existing generative model-based approaches to linear inverse problems typically use the acquired noisy measurement to condition or guide sampling in the image domain. In this work, we introduce Dual Flow, a novel joint flow model for solving linear inverse problems by jointly estimating the clean image and its corresponding noise-free measurement from the observation. Specifically, Dual Flow formulates image reconstruction and measurement denoising as a coupled estimation problem, using coupled flows in the image and measurement domains. The acquired noisy measurement $\mathbf{y}\_0$ is used only to initialize the measurement state; thereafter, the image and measurement states are jointly updated based on their current values. By construction, the final image and measurement estimates are guaranteed to satisfy the underlying forward model. We derive the sampling updates for the joint flow and show that they are governed by the conditional mean of the clean image given the current joint state. We further derive a closed-form expression for a sufficient statistic of the joint state and show that the required conditional mean can be obtained by solving an image-domain Gaussian denoising problem involving operator-dependent, correlated noise. We train a velocity-prediction network using this formulation to estimate the conditional mean from the derived sufficient statistic. Dual Flow requires no hyperparameter tuning beyond selecting the number of inference steps and achieves substantially shorter reconstruction times than competing methods. Extensive experiments across various linear inverse problems and image datasets demonstrate state-of-the-art performance in both distortion metrics and perceptual quality. Additional analyses assess robustness to model mismatch, as well as the ability to generate diverse plausible reconstructions and characterize reconstruction uncertainty.
