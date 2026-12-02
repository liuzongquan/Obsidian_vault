---
title: "Enhancing Transferability of Targeted Adversarial Attacks for Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02212"
tags: ["GSOD", "目标检测对抗", "迁移攻击"]
---

# Enhancing Transferability of Targeted Adversarial Attacks for Object Detection

提出GSOD网格洗牌变换，提升目标检测定向对抗样本的跨架构迁移性与检测性能下降幅度。

[阅读原文](https://arxiv.org/abs/2612.02212)

## 内容

arXiv:2612.02212v1 Announce Type: new
Abstract: Safety-critical object detection systems based on deep neural networks can be compromised by adversarial examples, which are inputs altered by small, bounded perturbations. Beyond affecting a single model, these perturbations can also transfer from a source model to deceive unknown detectors. In this work, we focus on targeted misclassification, which allows attackers to introduce specific malicious behaviours into the system. To generate transferable attacks, current methods rely on surrogate ensembling or loss engineering, and still transfer poorly across architectures, e.g., from CNN-based to Transformer-based detectors. In image classification, input transformations used as data augmentations improve the transferability of adversarial examples, but they have rarely been used for targeted attacks on detectors. To bridge these domains, we propose GSOD (Grid Shuffling for Object Detection), a targeted misclassification attack that adapts block-shuffling input transformations from classification to object detection. GSOD randomly shuffles the cells of a fixed uniform grid, with a new permutation for each view, and slices the bounding-box targets along the grid lines so that they move with their cells. Each view breaks the global scene layout while keeping valid, axis-aligned localization targets. This is meant to push the perturbation toward local object features rather than scene context. On PASCAL VOC, GSOD transfers the target class to more unseen detectors than prior targeted attacks. On both PASCAL VOC and MS COCO, it also causes the largest drop in detection performance (mAP and mAR) among the targeted attacks and input transformations we evaluate. Additionally, we provide insights into adapting classification-based transformations and composing ensembles for black-box attacks. Code is available at https://github.com/CEA-LIST/GSOD.
