---
title: "PoseBridge: Bridging the Skeletonization Gap for Zero-Shot Skeleton-Based Action Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.11497"
tags: ["PoseBridge", "零样本识别", "骨架动作"]
---

# PoseBridge: Bridging the Skeletonization Gap for Zero-Shot Skeleton-Based Action Recognition

提出PoseBridge桥接姿态估计中间表征与骨架-文本对齐，提升零样本动作识别。

[阅读原文](https://arxiv.org/abs/2605.11497)

## 内容

arXiv:2605.11497v3 Announce Type: replace
Abstract: Zero-shot skeleton-based action recognition (ZSSAR) is typically treated as a skeleton-text alignment problem: encode joint-coordinate sequences, align them with language, and classify unseen actions. We argue that this alignment is often too late. Skeletons are not complete action observations, but compressed outputs of human pose estimation (HPE); by the time alignment begins, human-object interactions and pose-relative visual cues may no longer be explicit. We call this upstream semantic loss. To address it, we propose PoseBridge, an HPE-aware ZSSAR framework that bridges intermediate HPE representations to skeleton-text alignment. Rather than adding an RGB action branch or object detector, PoseBridge extracts pose-anchored semantic cues from the same HPE process that produces skeletons, then transfers them through skeleton-conditioned bridging and semantic prototype adaptation. Across NTU-RGB+D 60/120, PKU-MMD, and Kinetics-200/400, PoseBridge improves ZSSAR performance under the evaluated protocols. On the Kinetics-200/400 PURLS benchmark, which contains in-the-wild videos with diverse scenes and action contexts, PoseBridge achieves substantial gains over prior ZSSAR methods, outperforming the strongest compared baseline by 13.3-17.4 points across all eight splits. Code is available at https://github.com/hyeon0819/PoseBridge.
