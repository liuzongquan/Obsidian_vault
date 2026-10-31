---
title: "Disentangling Latent Embeddings with Sparse Linear Concept Cones (SLiCC)"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2508.20322"
tags: ["SLiCC", "概念解耦", "稀疏字典"]
---

# Disentangling Latent Embeddings with Sparse Linear Concept Cones (SLiCC)

提出SLiCC稀疏线性概念锥，将视觉嵌入分解为多标签引导的稀疏概念分量，支持检索与概念编辑。

[阅读原文](https://arxiv.org/abs/2508.20322)

## 内容

arXiv:2508.20322v2 Announce Type: replace
Abstract: Pretrained vision models encode semantic information in latent embedding spaces that are useful for downstream tasks. We hypothesize that this information can be disentangled to separate the content of complex scenes by decomposing each embedding into multiple concept-specific components. We propose Sparse Linear Concept Cones (SLiCC), a supervised dictionary learning approach that estimates a linear synthesis model consisting of sparse, non-negative combinations of groups of dictionary atoms, whose group-wise activity is guided by multi-label information. Each concept-specific component is a non-negative combination of atoms associated with a label and lies in a corresponding concept cone. We introduce an alternating optimization algorithm and an autoencoder formulation of SLiCC. We apply SLiCC to three types of CLIP and DINOv2 embeddings across five datasets. For CLIP, we additionally exploit image-text alignment to enable a self-supervised SLiCC. We also introduce a fully unsupervised autoencoder that enforces group sparsity based on the norm of neuron activations. Quantitative results show that supervised SLiCC improves concept-filtered image retrieval over unfiltered embeddings, including retrieval of finer-grained information not provided during training. Beyond retrieval of individual concepts, the disentangled components enable concept deletion and recombination across images. We further explore conditional image generation using Image-to-Prompt, with qualitative results illustrating retrieval and generation from manipulated concept representations.
