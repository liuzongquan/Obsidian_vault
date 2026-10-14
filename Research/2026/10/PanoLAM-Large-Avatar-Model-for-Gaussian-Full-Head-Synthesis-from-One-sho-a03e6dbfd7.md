---
title: "PanoLAM: Large Avatar Model for Gaussian Full-Head Synthesis from One-shot Unposed Image"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2509.07552"
tags: ["PanoLAM", "高斯头重建", "单图"]
---

# PanoLAM: Large Avatar Model for Gaussian Full-Head Synthesis from One-shot Unposed Image

提出前馈框架PanoLAM，从单张无姿态图像重建高斯全头模型。

[阅读原文](https://arxiv.org/abs/2509.07552)

## 内容

arXiv:2509.07552v3 Announce Type: replace
Abstract: We present a feed-forward framework for static Gaussian full-head reconstruction and novel-view rendering from a single unposed image. Unlike previous work that relies on time-consuming GAN inversion and test-time optimization, our framework can reconstruct the Gaussian full-head model given a single unposed image in a single forward pass. This enables fast reconstruction and rendering during inference. To mitigate the lack of large-scale 3D head assets, we propose a large-scale synthetic dataset from trained 3D GANs and train our framework using only synthetic data. For efficient high-fidelity generation, we introduce a coarse-to-fine Gaussian head generation pipeline, where sparse points from the FLAME model interact with the image features by transformer blocks for feature extraction and coarse shape reconstruction, which are then densified for high-fidelity reconstruction. To fully leverage the prior knowledge residing in pretrained 3D GANs for effective reconstruction, we propose a dual-branch framework that effectively aggregates the structured spherical triplane feature and unstructured point-based features for more effective Gaussian head reconstruction. Experimental results show the effectiveness of our framework compared to existing work. The dataset is available at https://github.com/PanoLAM/PanoLAM\_Dataset.
