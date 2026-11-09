---
title: "Remote Sensing Change Detection via Weak Temporal Supervision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.02126"
tags: ["变化检测", "弱时间监督", "遥感"]
---

# Remote Sensing Change Detection via Weak Temporal Supervision

利用单时相数据集新增时相观测构造弱标签训练变化检测，在FLAIR与IAILD扩展集取得有竞争力表现。

[阅读原文](https://arxiv.org/abs/2601.02126)

## 内容

arXiv:2601.02126v2 Announce Type: replace-cross
Abstract: Semantic change detection in remote sensing aims to identify land cover changes between bi-temporal image pairs. Progress in this area has been limited by the scarcity of annotated datasets, as pixel-level annotation is costly and time-consuming. To address this, recent methods leverage synthetic data or generate artificial change pairs, but transferring change detection models across datasets and acquisition conditions remains challenging. In this work, we introduce a weak temporal supervision strategy that leverages additional temporal observations of existing single-temporal datasets, without requiring any new annotations. Specifically, we extend single-date remote sensing datasets with new observations acquired at different times and train a change detection model by assuming that real bi-temporal pairs mostly contain no change, while pairing images from different locations to generate change examples. To handle the inherent noise in these weak labels, we employ an object-aware change map generation and an iterative refinement process. We validate our approach on extended versions of the FLAIR and IAILD aerial datasets, showing competitive zero-shot and low-data regime performance. Lastly, we showcase results over large areas in France, highlighting the scalability potential of our method.
