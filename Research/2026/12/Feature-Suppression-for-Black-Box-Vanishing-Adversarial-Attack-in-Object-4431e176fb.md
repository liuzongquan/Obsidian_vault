---
title: "Feature Suppression for Black-Box Vanishing Adversarial Attack in Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02148"
tags: ["FS-V", "消失攻击", "黑盒迁移"]
---

# Feature Suppression for Black-Box Vanishing Adversarial Attack in Object Detection

提出与任务头无关的FS-V方法，通过抑制骨干特征实现跨架构的黑盒目标消失攻击。

[阅读原文](https://arxiv.org/abs/2612.02148)

## 内容

arXiv:2612.02148v1 Announce Type: new
Abstract: Although deployed in real-world systems, object detection architectures remain vulnerable to adversarial examples. In black-box settings, attack transferability is generally limited when transferring across different network architectures. Although adversarial transferability is investigated for untargeted degradation or targeted misclassification, vanishing attacks that erase all detections remain understudied. Generating these attacks is difficult due to the architectural diversity of task heads. In this paper, we propose Feature Suppression for Vanishing (FS-V), a head-agnostic attack that forces detection disappearance on unseen victim models. Instead of optimizing head-level losses, FS-V minimizes intermediate backbone activations to suppress the shared feature representation space, avoiding task head overfitting. Through evaluations on MS COCO, we show that FS-V improves black-box transferability, especially in cross-architecture settings, compared to head-centric attacks. As a byproduct, we show that backbone-level feature activation suppression is task-head-independent, achieving vanishing when separately applied to instance segmentation, panoptic segmentation, and human pose estimation without task-specific heads. Code is available at https://github.com/CEA-LIST/FS-V.
