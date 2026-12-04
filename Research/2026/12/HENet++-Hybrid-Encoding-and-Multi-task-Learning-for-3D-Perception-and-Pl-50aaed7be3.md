---
title: "HENet++: Hybrid Encoding and Multi-task Learning for 3D Perception and Planning in Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.07106"
tags: ["HENet++", "多任务3D感知", "自动驾驶"]
---

# HENet++: Hybrid Encoding and Multi-task Learning for 3D Perception and Planning in Autonomous Driving

提出混合编码与多任务学习框架HENet++，短期帧用大编码器、长期上下文用轻量编码器并分离稠密背景与稀疏前景特征，在nuScenes与NAVSIM达领先。

[阅读原文](https://arxiv.org/abs/2511.07106)

## 内容

arXiv:2511.07106v3 Announce Type: replace
Abstract: Three-dimensional feature extraction and multi-task perception are fundamental components of modern autonomous driving systems. Although large image encoders, high-resolution inputs, and long temporal contexts can substantially improve representation quality and overall performance, jointly leveraging these strategies remains challenging due to prohibitive computational costs during both training and inference. Furthermore, different perception tasks often require distinct feature representations, making it difficult for a unified architecture to achieve end-to-end multi-task performance comparable to specialized single-task systems. To address these challenges, we propose HENet++, a unified framework for multi-task 3D perception and end-to-end autonomous driving that employs a hybrid image encoding strategy, using a large encoder for short-term frames and a lightweight encoder for long-term temporal context to strike a favorable balance between accuracy and efficiency. The framework jointly extracts dense background features and sparse foreground features, enabling task-specific representations that reduce cumulative errors and provide richer information for downstream prediction and planning modules. HENet++ is compatible with diverse 3D feature extraction pipelines and supports multi-modal inputs, including camera and radar data. Extensive experiments demonstrate state-of-the-art performance on the nuScenes multi-task 3D perception benchmark, achieving the lowest collision rate on the nuScenes planning benchmark and higher PDMS on the NAVSIM benchmark.
