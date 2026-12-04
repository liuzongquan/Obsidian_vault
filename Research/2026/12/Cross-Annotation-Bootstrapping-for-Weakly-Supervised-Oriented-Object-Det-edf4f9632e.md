---
title: "Cross-Annotation Bootstrapping for Weakly Supervised Oriented Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05327"
tags: ["CAB-OOD", "弱监督检测", "定向目标"]
---

# Cross-Annotation Bootstrapping for Weakly Supervised Oriented Object Detection

提出跨标注自举CAB-OOD，联合HBox与点监督学习，DOTA-v1.0达69.67 AP50。

[阅读原文](https://arxiv.org/abs/2612.05327)

## 内容

arXiv:2612.05327v1 Announce Type: new
Abstract: Reducing annotation effort is central to weakly supervised oriented object detection. Horizontal boxes (HBoxes) provide object extents, while points offer a lower-cost alternative lacking spatial extent. Under partial weak supervision, however, point-only learning achieves lower detection accuracy than HBox-supervised learning. To bridge this gap without costly relabeling, we propose Cross-Annotation Bootstrapping for Oriented Object Detection (CAB-OOD), where HBox- and point-supervised learners mutually complement each other across disjointly annotated image sets. An HBox learner and a Point learner share a backbone and are trained jointly on HBox-labeled, point-labeled, and unlabeled images. Each receives complementary supervision: annotated HBox extents provide geometry targets for the Point learner, while point-labeled images extend classification supervision for the HBox learner. A Unified RBox head learns from both learners' pseudo-RBox targets and feeds its predictions back to the Point learner on unlabeled images, forming a bootstrapping loop. On the DOTA-v1.0 validation set, replacing HBoxes with points on half of the labeled images retains accuracy comparable to a recent partial weak-supervision method using only HBoxes at 10%, 20%, and 30% labeled-image coverage. With HBoxes on 30% of the images and points on a separate 30%, CAB-OOD reaches 69.67 AP50, exceeding a recent full-HBox weakly supervised method at 69.26. Under the same HBox annotation budget, CAB-OOD further gains 1.53-2.63 AP50 without additional point annotations.
