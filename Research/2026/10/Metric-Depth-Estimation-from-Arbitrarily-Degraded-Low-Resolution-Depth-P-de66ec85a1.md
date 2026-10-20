---
title: "Metric Depth Estimation from Arbitrarily Degraded Low-Resolution Depth Prompts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.09510"
tags: ["AdaDS", "深度估计", "扩散采样"]
---

# Metric Depth Estimation from Arbitrarily Degraded Low-Resolution Depth Prompts

AdaDS利用高斯平滑收敛性自适应选择扩散起点步，从任意退化低分辨率深度提示恢复度量深度。

[阅读原文](https://arxiv.org/abs/2602.09510)

## 内容

arXiv:2602.09510v2 Announce Type: replace
Abstract: We propose AdaDS, an Adaptive Diffusion Sampling framework for prompted metric depth estimation, which estimates high-resolution metric depth from an image and an arbitrarily degraded low-resolution depth prompt. This setting is commonly studied as depth super-resolution, where existing methods typically regress depth directly without an explicit prior over high-quality depth, and thus often produce artifacts under severe or unseen degradations. In contrast, AdaDS exploits the contraction property of Gaussian smoothing: as noise accumulates in the forward diffusion process, the noisy distributions of degraded prompts and their high-quality counterparts converge toward an isotropic Gaussian prior, while the prompt content is gradually erased. Accordingly, AdaDS refines the prompt and estimates its uncertainty to adaptively select a starting timestep, and injects learned noise to place the intermediate sample in a high-density region of the depth distribution learned by a pre-trained diffusion model. Denoising from this sample yields high-quality depth with fine-grained details and corrects residual errors, even under imperfect prompt refinement. Experiments on real-world and synthetic benchmarks demonstrate its superior zero-shot generalization and robustness to diverse degradations.
