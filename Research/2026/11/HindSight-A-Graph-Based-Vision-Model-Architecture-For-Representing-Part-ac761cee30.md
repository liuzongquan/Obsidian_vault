---
title: "HindSight: A Graph-Based Vision Model Architecture For Representing Part-Whole Hierarchies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2104.03722"
tags: ["HindSight", "部件整体层级", "图视觉模型"]
---

# HindSight: A Graph-Based Vision Model Architecture For Representing Part-Whole Hierarchies

提出HindSight图式视觉架构，将图像多层级切块建模为全连接图以编码部件-整体层级信息。

[阅读原文](https://arxiv.org/abs/2104.03722)

## 内容

arXiv:2104.03722v2 Announce Type: replace-cross
Abstract: This paper presents a model architecture for encoding the representations of part-whole hierarchies in images in form of a graph. The idea is to divide the image into patches of different levels and then treat all of these patches as nodes for a fully connected graph. A dynamic feature extraction module is used to extract feature representations from these patches in each graph iteration. This enables us to learn a rich graph representation of the image that encompasses the inherent part-whole hierarchical information. Utilizing proper self-supervised training techniques, such a model can be trained as a general purpose vision encoder model which can then be used for various vision related downstream tasks (e.g., Image Classification, Object Detection, Image Captioning, etc.).
