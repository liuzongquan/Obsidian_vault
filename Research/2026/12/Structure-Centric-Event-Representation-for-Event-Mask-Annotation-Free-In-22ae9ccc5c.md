---
title: "Structure-Centric Event Representation for Event-Mask-Annotation-Free Instance Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 63
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03261"
tags: ["事件相机", "实例分割", "无掩码标注"]
---

# Structure-Centric Event Representation for Event-Mask-Annotation-Free Instance Segmentation

提出以轮廓为主的事件结构图与RGB高频蒸馏，实现无需事件掩码标注的实例分割。

[阅读原文](https://arxiv.org/abs/2612.03261)

## 内容

arXiv:2612.03261v1 Announce Type: new
Abstract: The sparse and asynchronous nature of event streams makes dense annotation difficult, leading to a persistent shortage of labeled data for supervised event segmentation. Event-Mask-Annotation-Free (EMAF) learning offers a promising alternative, yet existing methods either reconstruct pseudo-images or transfer knowledge directly to event voxels. The former often introduces artifacts and suppresses high-frequency structures, while the latter suffers from representation mismatch with pretrained image models. To address this bottleneck, we propose a representation-oriented transfer framework for EMAF event segmentation. Instead of recovering dense appearance, we learn a contour-dominant event structural map supervised by RGB high-frequency cues during distillation. This representation preserves sparse event contours, avoids reconstruction-induced hallucination and information loss, and better matches the structural priors of the Segment Anything Model (SAM). To further improve cross-modal compatibility, we introduce spatial prior adaptation and sparse token alignment within the distillation pipeline. Extensive experiments show that our method consistently outperforms reconstruction-based and voxel-based transfer paradigms while maintaining competitive parameter efficiency.
