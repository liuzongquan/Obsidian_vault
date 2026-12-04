---
title: "Instance-Annotated Pseudo-Neuron Image Synthesis via GAN-Diffusion model for Superior Instance Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05552"
tags: ["伪神经元图像", "实例分割", "GAN扩散"]
---

# Instance-Annotated Pseudo-Neuron Image Synthesis via GAN-Diffusion model for Superior Instance Segmentation

提出GAN与扩散两阶段生成带实例标注的伪神经元图像，缓解神经元分割数据稀缺。

[阅读原文](https://arxiv.org/abs/2612.05552)

## 内容

arXiv:2612.05552v1 Announce Type: new
Abstract: Accurate neuron instance segmentation is critically important in neuroscience. Although deep learning has become the dominant solution, its performance is heavily constrained by the scarcity of large-scale, instance-level annotated datasets, as manual pixel-level annotation is labor-intensive, particularly in densely clustered regions like the dentate gyrus of the hippocampus. To overcome this data bottleneck, we propose a novel two-stage framework leveraging a generative adversarial network (GAN) and a diffusion model (DM) to generate large-scale and diverse pseudo-neuron images with instance-level annotations (e.g. neuron centroids). In the first stage, a GAN is employed to generate coarse pseudo-neuron images. We design a centroid loss function to avoid neuron loss from synthetic content images to generated coarse pseudo-neuron images, and introduce a contrastive loss function that compares generated pseudo-neurons with positive and negative samples in feature space to ensure semantic accuracy and morphological realism. In the second stage, a DM refines these coarse images, incorporating a centroid-guided attention module to improve intracellular cavity that could affect segmentation performance. Extensive experiments validate that our generated images maintain precise one-to-one correspondence with the synthetic content images in terms of cell quantity and position, while successfully reproducing texture and morphological features of real neurons. The resulting large-scale and diverse pseudo-neuron dataset can serve either as a standalone training set or as an extension to real neuron dataset for training neuron detection networks. Subsequent neuron instance segmentation, guided by the detected centroids through a competitive region-growing method, shows a significant performance improvement.
