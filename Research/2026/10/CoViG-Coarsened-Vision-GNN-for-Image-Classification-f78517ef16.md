---
title: "CoViG: Coarsened Vision GNN for Image Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21321"
tags: ["CoViG", "图粗化", "ViG加速"]
---

# CoViG: Coarsened Vision GNN for Image Classification

论文提出CoViG，在图视觉网络中加入MinCUT池化，ImageNet上以约51% FLOPs达到原ViG精度。

[阅读原文](https://arxiv.org/abs/2610.21321)

## 内容

arXiv:2610.21321v1 Announce Type: new
Abstract: Although Graph Neural Networks are widely used in various domains, they remained mostly unexplored in computer vision. Convolutional Neural Networks and Vision Transformers were leading the field, until the quite recent introduction of Vision Graphs (ViG) that treat images as a set of nodes and apply graph convolution on their k-NN graphs. ViGs show impressive accuracy on image classification but their computational cost remains relatively high. Inspired by optimization methods for GNNs, we present CoViG, a novel approach combining graph coarsening and ViGs. Our method introduces an additional MinCUT pooling step within the Grapher component of intermediate ViG blocks. By simplifying the intermediate graphs and thus decreasing the number of nodes of specific blocks, our approach considerably reduces the computational cost of ViG during inference. We evaluated our approach on ImageNet with several ViG architectures, and we obtained accuracies equivalent to the original ViG models with only about 51\% of FLOPs.
