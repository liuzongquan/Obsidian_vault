---
title: "FastDIRE: Accelerating Diffusion-Generated Image Detection with Multi-Level Reconstruction Errors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03220"
tags: ["FastDIRE", "扩散图像检测", "重建误差"]
---

# FastDIRE: Accelerating Diffusion-Generated Image Detection with Multi-Level Reconstruction Errors

提出FastDIRE多级重建误差框架，将U-Net评估从40次降至3次并保持检测精度。

[阅读原文](https://arxiv.org/abs/2612.03220)

## 内容

arXiv:2612.03220v1 Announce Type: cross
Abstract: Diffusion models can generate highly realistic images, creating a need for accurate and efficient detectors to mitigate potential misuse and associated ethical concerns. Diffusion Reconstruction Error (DIRE) achieves strong detection performance by exploiting the difference between an input image and its diffusion-based reconstruction. However, its default inference procedure requires tens of forward and reverse diffusion steps, each involving an evaluation of a large neural network, which limits practical deployment.
We propose FastDIRE, a multi-level reconstruction error framework that uses error signals at intermediate noise levels rather than relying solely on the final reconstruction. By aggregating these complementary signals, FastDIRE shortens the diffusion trajectory while retaining discriminative information by properly balancing the estimation bias and variance. Our experiments show that using reconstruction errors from three levels achieves detection accuracy nearly identical to that of DIRE while reducing the number of U-Net evaluations from 40 to 3. Across additional cross-generator, cross-dataset, and image-perturbation experiments, FastDIRE matches or even slightly improves upon DIRE and outperforms a range of baselines.
