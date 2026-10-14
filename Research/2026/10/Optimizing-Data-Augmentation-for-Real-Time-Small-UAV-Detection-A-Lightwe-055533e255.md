---
title: "Optimizing Data Augmentation for Real-Time Small UAV Detection: A Lightweight Context-Aware Approach"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.19999"
tags: ["YOLOv11", "数据增强", "无人机检测"]
---

# Optimizing Data Augmentation for Real-Time Small UAV Detection: A Lightweight Context-Aware Approach

提出结合Mosaic与HSV的轻量上下文数据增强流程，提升实时小型无人机检测精度。

[阅读原文](https://arxiv.org/abs/2604.19999)

## 内容

arXiv:2604.19999v2 Announce Type: replace
Abstract: Visual detection of Unmanned Aerial Vehicles (UAVs) is a critical task in surveillance systems due to their small physical size and environmental challenges. Although deep learning models have achieved significant progress, deploying them on edge devices necessitates the use of lightweight models, such as YOLOv11 Nano, which possess limited learning capacity. In this research, an efficient and context-aware data augmentation pipeline, combining Mosaic strategies and HSV color-space adaptation, is proposed to enhance the performance of these models. Experimental results on four standard datasets demonstrate that the proposed approach, compared to heavy and instance-level methods like Copy-Paste, not only prevents the generation of synthetic artifacts and overfitting but also significantly improves mean Average Precision (mAP) across all scenarios. Furthermore, the evaluation of generalization capability under foggy conditions revealed that the proposed method offers the optimal balance between Precision and stability for real-time systems, whereas alternative methods, such as MixUp, are effective only in specific applications.
