---
title: "SPRUNN: Structural Proximity for Pruning in Deep Neural Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32317"
tags: ["SPRUNN", "滤波器剪枝", "结构邻近"]
---

# SPRUNN: Structural Proximity for Pruning in Deep Neural Networks

基于结构邻近度计算滤波器相似性做剪枝，并结合全连接层细粒度剪枝与重训学习率精调。

[阅读原文](https://arxiv.org/abs/2611.32317)

## 内容

arXiv:2611.32317v1 Announce Type: cross
Abstract: Deep Neural Networks (DNNs) have demonstrated significant accuracy across various machine learning tasks. However, these networks suffer from a huge number of parameters and computations, which leads to time-consuming processes. Consequently, parameter pruning approaches have been proposed to compress DNNs and efficiently implement them. The main challenge in pruning is selecting the appropriate parameters for pruning without significantly damaging the accuracy. In this paper, we propose SPRUNN, an algorithmic pruning approach based on the structural proximity criterion for filter pruning in convolutional layers of deep neural networks. Structural Proximity (SP) calculates filter similarity by considering all filters and comparing each one with the others, effectively identifying less important filters for pruning in the convolutional layers. Furthermore, we integrate this approach with fine-grained pruning in Fully Connected(FC)layerstocompresstheDNNsthatinclude both convolutional and FC layers.Toenhancetheaccuracyoftheprunedmodel,weproposealearning rate refinement strategy during the retraining phase. Experimental results demonstrate that SPRUNN achieves significant compression with high accuracy across diverse architectures and datasets.
