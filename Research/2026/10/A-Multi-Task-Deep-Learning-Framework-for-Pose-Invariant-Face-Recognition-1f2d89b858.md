---
title: "A Multi-Task Deep Learning Framework for Pose-Invariant Face Recognition and Facial Landmark Localization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16849"
tags: ["CPLFW", "姿态不变人脸", "多任务学习"]
---

# A Multi-Task Deep Learning Framework for Pose-Invariant Face Recognition and Facial Landmark Localization

提出多任务框架联合姿态不变人脸识别与五点关键点定位，验证准确率81.58%。

[阅读原文](https://arxiv.org/abs/2610.16849)

## 内容

arXiv:2610.16849v1 Announce Type: new
Abstract: Face recognition systems often experience performance degradation under large pose variations due to changes in facial appearance and visibility of discriminative features. This study presents a multi-task deep learning framework that jointly addresses pose-invariant face recognition and facial landmark localization within a unified architecture.
To enable simultaneous optimization of identity recognition and facial structure learning, the original Cross-Pose Labeled Faces in the Wild (CPLFW) dataset was adapted into a multi-task learning dataset by associating facial images with identity labels and five-point landmark annotations. The proposed framework consists of two task-specific branches operating on a common facial input: a ResNet50-based branch for identity recognition and an EfficientNetV2B0-based branch with spatial attention for facial landmark localization. The two objectives are jointly optimized using a weighted multi-task loss, allowing the model to learn complementary semantic and spatial facial representations.
The proposed framework was evaluated on the prepared CPLFW-based multi-task dataset. Unlike the original CPLFW benchmark, which focuses primarily on identity recognition, the proposed dataset adaptation incorporates five-point facial landmark annotations to enable joint recognition and localization learning. Experimental results demonstrate that the model achieves a validation recognition accuracy of 81.58% and a facial landmark localization mean squared error of 96.38. The results indicate that combining identity classification and landmark regression within a single optimization framework provides an effective approach for learning robust facial representations under cross-pose conditions
The proposed method demonstrates the potential of multi-task learning and attention-based feature refinement for unconstrained facial analysis.
