---
title: "Learning All-in-One Face Analysis Model from Unlabeled Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36855"
tags: ["AIO-Face", "无监督人脸分析", "视频表征"]
---

# Learning All-in-One Face Analysis Model from Unlabeled Video

AIO-Face从无标注人脸视频学习统一表征，用于关键点、识别和动作单元检测，性能接近部分监督方法。

[阅读原文](https://arxiv.org/abs/2611.36855)

## 内容

arXiv:2611.36855v1 Announce Type: new
Abstract: In this paper, we present an all-in-one facial analysis model called AIO-Face. Our model is designed to learn robust representations from unlabeled facial videos, which can be utilized for various downstream tasks such as facial landmark detection, face recognition, and facial action unit detection. The proposed method consists of three components: a feature disentanglement module, a target generation module, and a cycle-consistency regularization module. The feature disentanglement module, formed by two encoders, is able to distinguish between instance-specific features and instance-irrelevant features presented in the input facial videos. Subsequently, the target generation module produces new facial images through strategic feature combinations. To make our unsupervised learning approach more efficient, we incorporate cycle-consistency regularization. This component constrains the model to disentangle two distinct facial representations and provides additional supervision during model training. We conducted extensive experiments on various datasets for face alignment, face recognition, and facial action unit detection. The results show that our approach outperforms the evaluated unsupervised learning baselines and is comparable to some supervised approaches. Furthermore, we also evaluate the model's performance in face reenactments, where it surpassed several leading systems.
