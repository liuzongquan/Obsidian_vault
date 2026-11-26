---
title: "Incorporating the Knowledge Distillation to Improve the EfficientNet Transfer Learning Capability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34025"
tags: ["知识蒸馏", "EfficientNet", "迁移学习"]
---

# Incorporating the Knowledge Distillation to Improve the EfficientNet Transfer Learning Capability

用知识蒸馏把大EfficientNet知识迁移到小模型，部分小模型性能反超标准迁移的大模型。

[阅读原文](https://arxiv.org/abs/2611.34025)

## 内容

arXiv:2611.34025v1 Announce Type: cross
Abstract: Due to the Deep Learning requirement for a large training dataset, Transfer Learning has become a central method in the field of Computer Vision, which heavily used Deep Learning. Since the adoption of transfer learning in the field, the performance of the models in computer vision is significantly upgraded. The common transfer learning practice in computer vision research is to use state-of-the-art architectures in the ImageNet dataset as the backbone network. The best performing architecture in ImageNet is currently held by EfficientNet, which is a set of architectures that were progressively grown from a baseline architecture.
By observing the EfficientNet development approach, it is natural to hypothesize that the smaller EfficientNet architecture is capable to contain the knowledge of the larger architecture. This hypothesis comes from the fact that the larger EfficientNet architecture was grown from the smaller architecture. Therefore, in this study, we experimented if it is beneficial to transfer the knowledge from the larger architecture to the smaller architecture of the EfficientNet. To achieve this goal, we proposed a transfer learning method that uses Knowledge Distillation as the knowledge transfer mechanism from the larger to smaller architecture. We found that the proposed method is able to upgrade the performance of each of the EfficientNet architecture. Several smaller architectures are even able to outperform the larger architecture that was trained using the standard transfer learning method.
