---
title: "CADRoom3D: One Image, Shared Geometry, Structured Rooms"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06233"
tags: ["CADRoom3D", "单图CAD重建", "房间结构"]
---

# CADRoom3D: One Image, Shared Geometry, Structured Rooms

提出CADRoom3D以前馈方式从单图恢复CAD物体与房间结构，ScanNet检索对齐准确率由21.0%升至35.4%，8物体图像推理约63ms。

[阅读原文](https://arxiv.org/abs/2612.06233)

## 内容

arXiv:2612.06233v1 Announce Type: new
Abstract: CADRoom3D recovers CAD objects and room structure from a single image in a feed-forward manner. The result is a compact 3D representation of the scene in the image. Using shared scene-wide geometric features, CADRoom3D performs object-normalized pose regression and produces CAD retrieval embeddings and plane sets. Lightweight heads sit on top of a feed-forward geometry transformer that serves as the image-level backbone. To exploit retrieved shape information while accommodating imperfect matches, we combine CAD-free and CAD-conditioned pose hypotheses at little additional cost. On ScanNet, CADRoom3D improves the state of the art from 21.0% to 35.4% in retrieval-aware alignment accuracy and from 50.5% to 69.6% in camera-frustum plane AP. Our CAD alignment generalizes zero-shot, and our pose regression heads outperform state-of-the-art CAD-free and CAD-conditioned pose estimators. CADRoom3D is fast, running in 63 ms (excluding segmentation) for an image containing 8 objects.
