---
title: "S3AL: Scaling 3D Hand-Object Annotation for Mesh-Free Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38666"
tags: ["S3AL", "手物交互", "3D标注"]
---

# S3AL: Scaling 3D Hand-Object Annotation for Mesh-Free Learning

提出低成本3D手物标注框架，标注超100万帧训练前馈预测器，零样本泛化到未见物体。

[阅读原文](https://arxiv.org/abs/2611.38666)

## 内容

arXiv:2611.38666v1 Announce Type: new
Abstract: Learning from human experience is central to embodied foundation models, yet requires accurate 3D hand-object interaction (HOI) annotations. Existing methods struggle with in-the-wild videos due to inaccurate reconstruction, costly optimization, or expensive agentic pipelines. We present S3AL, a framework aiming to Scale 3D hand-object Annotation for mesh-free Learning, which recovers dense 3D labels from monocular videos at over 10x lower annotation cost than prior methods. S3AL integrates pretrained hand, depth, and mesh priors with VLM-based verification for metric-scale estimation and pose selection, followed by contact-aware optimization, VLM filtering, and temporal refinement. It outperforms depth-assisted pose trackers and monocular HOI methods across all evaluated metrics, resulting in significantly higher quality while substantially reducing the cost. Using S3AL, we annotate over 1M in-the-wild frames to train a feed-forward predictor of mesh-free, object-centric 3D representations. Given an RGB image, object mask, and estimated hand poses, the model predicts a canonical object frame with metric pose and extent, refined hand poses, and signed hand-to-object surface distances. The predictor outperforms depth- and mesh-based baselines and generalizes zero-shot to unseen objects and third-person views. These results demonstrate that feed-forward visual models can infer structured 3D hand-object geometry without explicit mesh reconstruction, offering a scalable foundation for 3D interaction understanding.
