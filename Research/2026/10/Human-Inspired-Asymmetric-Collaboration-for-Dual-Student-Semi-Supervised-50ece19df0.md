---
title: "Human-Inspired Asymmetric Collaboration for Dual-Student Semi-Supervised Medical Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18133"
tags: ["HAC", "半监督分割", "双学生框架"]
---

# Human-Inspired Asymmetric Collaboration for Dual-Student Semi-Supervised Medical Image Segmentation

提出人启发非对称协作框架HAC，通过难度校准与几何保持提升半监督医学图像分割。

[阅读原文](https://arxiv.org/abs/2610.18133)

## 内容

arXiv:2610.18133v1 Announce Type: new
Abstract: Dual-student learning enriches predictive diversity in SSMIS by introducing a strongly augmented view alongside a weakly augmented view. Insufficient strong augmentation may homogenize the students, whereas excessive augmentation can corrupt anatomical evidence and destabilize collaboration. This challenge echoes feedback-regulated human instruction, where learners receive differentiated tasks and the task difficulty is continually adjusted according to their evolving responses. Inspired by these, we propose Human-Inspired Asymmetric Collaboration (HAC), a closed-loop dual-student framework that maintains weak--strong learning through adaptive difficulty calibration and geometry preservation. Specifically, Reinforcement-guided Difficulty Calibration (RDC) formulates strong-augmentation control as a window-level reinforcement learning process, using augmentation history, realized perturbations, and training responses to dynamically adjust the augmentation magnitude, operation number, and magnitude range. Meanwhile, the Gramian Geometry Preservation Constraint (G2PC) preserves the early-stage three-branch geometry through global volume and pairwise area constraints, preventing shared supervision from homogenizing the two students. Comprehensive evaluations across LA, Pancreas, and BraTS-2019 validate both the segmentation effectiveness and capability-aware difficulty calibration of HAC.
