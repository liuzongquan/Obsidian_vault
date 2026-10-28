---
title: "Ctrl-A: Control-Driven Machine Learning using Adaptive Online Data Augmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.21819"
tags: ["Ctrl-A", "自动数据增强", "控制回路"]
---

# Ctrl-A: Control-Driven Machine Learning using Adaptive Online Data Augmentation

提出Ctrl-A，用控制回路在线调整各增强算子强度分布，多个图像分类基准具竞争力。

[阅读原文](https://arxiv.org/abs/2603.21819)

## 内容

arXiv:2603.21819v2 Announce Type: replace-cross
Abstract: We introduce ControlAugment (Ctrl-A), an automated data augmentation algorithm for image-vision tasks, which incorporates principles from control theory for online adjustment of augmentation strength distributions during model training. Ctrl-A eliminates the need for initialization of individual augmentation strengths. Instead, augmentation strength distributions are dynamically, and individually, adapted during training based on a control-loop architecture and what we define as relative operation response curves. Using an operation-dependent update procedure provides Ctrl-A with the potential to reduce the use of augmentation operations that negatively impact model performance, alleviating the need to manually engineer augmentation policies for new image classification tasks. Experiments on the CIFAR-10, CIFAR-100, SVHN-core, and Tiny ImageNet benchmark datasets using WideResNet-28-10 and ResNet architectures demonstrate that Ctrl-A provides competitive performance across a range of image classification benchmarks.
