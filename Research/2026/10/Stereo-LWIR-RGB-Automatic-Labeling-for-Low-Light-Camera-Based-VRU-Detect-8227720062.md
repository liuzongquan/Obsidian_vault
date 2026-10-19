---
title: "Stereo LWIR-RGB Automatic Labeling for Low-Light Camera-Based VRU Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23621"
tags: ["LWIR-RGB", "低光检测", "自动标注"]
---

# Stereo LWIR-RGB Automatic Labeling for Low-Light Camera-Based VRU Detection

提出基于LWIR-RGB立体对的低光VRU自动标注流程，无需专用对齐硬件，标签训练模型优于手工标注微调基线。

[阅读原文](https://arxiv.org/abs/2610.23621)

## 内容

arXiv:2610.23621v1 Announce Type: new
Abstract: VRU detection in low-light conditions is a key component in ensuring VRU safety during the most collision prone time of the day. Currently, advances in low-light detection are limited due to the lack of large scale datasets and automated labeling methods. Most autolabeling methods use RGB detections as their labels source, which cannot be replicated in low-light conditions. To fill this gap in this paper we present an automated pipeline for low-light VRU labeling. We use LWIR-RGB image pairs and source our labels from LWIR as VRUs differentiate from the background due to their body temperature. Unlike our previous work that relied on a complex hardware setup to align the two modalities, we perform this experiment using a LWIR-RGB stereo setup, lowering hardware complexity and cost, making the pipeline easier to reproduce. We evaluate method end-to-end on a dataset collected in the capital region of Finland. Models trained on our generated labels beat both off-the-shelf baselines and models fine tuned on a hand labeled subset on F1, mAP@50 and LAMR metrics when tested on a manually labeled dataset, and the result holds for two different LWIR detectors. This shows that low-light VRU autolabeling can be made both accessible and effective without specialized alignment hardware.
