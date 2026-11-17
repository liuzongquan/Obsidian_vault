---
title: "LENS: Replacing LayerNorm and Softmax in Transformers with Learnable Normalization States"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20331"
tags: ["LENS", "LayerNorm", "Softmax替代"]
---

# LENS: Replacing LayerNorm and Softmax in Transformers with Learnable Normalization States

提出可学习归一化状态LENS，将LayerNorm与Softmax改写为小MLP以适配GEMM，在ViT与Pythia上基本保持基线性能。

[阅读原文](https://arxiv.org/abs/2611.20331)

## 内容

arXiv:2611.20331v1 Announce Type: cross
Abstract: LayerNorm and attention Softmax are critical operations in Transformers. However, they cannot be efficiently mapped to General Matrix Multiplication (GEMM) computations on hardware. Therefore, modern hardware accelerator designs, such as NPUs on ASIC/FPGA, consume a large amount of hardware resources or chip area to implement their specific arithmetic units. Building on previous work about LayerNorm, Softmax, and their alternatives, we introduce Learnable Normalization States (LENS), a framework that reformulates LayerNorm as tiny MLPs by abstracting a common structure from related methods and extends this method to Softmax, which moves more of the computation in Transformers to GEMM as a hardware-friendly architecture. We evaluate LENS on image classification with Vision Transformers (ViT) and autoregressive language modeling with Pythia models, including generalization tests on WikiText and LAMBADA. Across these tasks, LENS matches or exceeds baseline performance in several vision settings and retains most of the baseline performance in the remaining vision and language experiments. These findings may suggest that hand-designed normalization and attention functions are not the only choice as alternatives to LayerNorm and Softmax. LENS also provides a basis for exploring Transformer architectures for resource-limited accelerators.
