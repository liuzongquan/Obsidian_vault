---
title: "Coarse-to-Fine Sparse Transformer for Hyperspectral Image Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2203.04845"
tags: ["CST", "高光谱重建", "稀疏Transformer"]
---

# Coarse-to-Fine Sparse Transformer for Hyperspectral Image Reconstruction

提出粗到细稀疏Transformer，将高光谱稀疏性嵌入深度重建。

[阅读原文](https://arxiv.org/abs/2203.04845)

## 内容

arXiv:2203.04845v4 Announce Type: replace
Abstract: Many algorithms have been developed to solve the inverse problem of coded aperture snapshot spectral imaging (CASSI), i.e., recovering the 3D hyperspectral images (HSIs) from a 2D compressive measurement. In recent years, learning-based methods have demonstrated promising performance and dominated the mainstream research direction. However, existing CNN-based methods show limitations in capturing long-range dependencies and non-local self-similarity. Previous Transformer-based methods densely sample tokens, some of which are uninformative, and calculate the multi-head self-attention (MSA) between some tokens that are unrelated in content. This does not fit the spatially sparse nature of HSI signals and limits the model scalability. In this paper, we propose a novel Transformer-based method, coarse-to-fine sparse Transformer (CST), firstly embedding HSI sparsity into deep learning for HSI reconstruction. In particular, CST uses our proposed spectra-aware screening mechanism (SASM) for coarse patch selecting. Then the selected patches are fed into our customized spectra-aggregation hashing multi-head self-attention (SAH-MSA) for fine pixel clustering and self-similarity capturing. Comprehensive experiments show that our CST significantly outperforms state-of-the-art methods while requiring cheaper computational costs. The code and models will be released at https://github.com/caiyuanhao1998/MST . An online Gradio demo is available at https://huggingface.co/spaces/CaiYuanhao/MST
