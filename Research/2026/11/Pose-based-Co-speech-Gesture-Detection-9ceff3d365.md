---
title: "Pose-based Co-speech Gesture Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27415"
tags: ["手势检测", "协同语音手势", "CTR-GCN"]
---

# Pose-based Co-speech Gesture Detection

在统一交叉验证设置下重评协同语音手势检测，发现既有性能难以复现，并提出CTR-GCN+BiLSTM在CABBS上超过MPSL。

[阅读原文](https://arxiv.org/abs/2611.27415)

## 内容

arXiv:2611.27415v1 Announce Type: new
Abstract: Co-speech gesture detection identifies the spans in which a speaker gestures (e.g., beat or semantic gestures) in video. As a first step in gesture annotation, it is crucial for studying human communicative behaviour. Despite the availability of automatic tools and models, co-speech gesture detection remains underexplored, and its current state of the art is unclear: existing methods have been evaluated using different datasets, experimental setups, and metrics, making their performance difficult to compare. To address this gap, we benchmark existing detectors using the same cross-validation folds across three datasets (MULTISIMO, GESRes, and CABBS), with evaluation at the frame, gesture-span, and window levels. Our results show that previously reported performance does not consistently transfer to this common evaluation setting. Performance varies substantially across datasets, particularly with gesture frequency, indicating that the task remains far from solved. We further propose a CTR-GCN + BiLSTM model that outperforms the previous best method, MPSL, on CABBS. Our results provide a more consistent basis for comparing existing approaches and highlight key challenges for future research on co-speech gesture detection.
