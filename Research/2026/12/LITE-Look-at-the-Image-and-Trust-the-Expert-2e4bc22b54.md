---
title: "LITE: Look at the Image and Trust the Expert"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41196"
tags: ["LITE", "深度伪造检测", "VLM专家"]
---

# LITE: Look at the Image and Trust the Expert

提出LITE，按图像退化条件路由到对应VLM专家，提升真实退化下深度伪造检测。

[阅读原文](https://arxiv.org/abs/2611.41196)

## 内容

arXiv:2611.41196v1 Announce Type: new
Abstract: Nowadays, Deepfake Detection in real-world conditions is still a challenging task as online content is frequently subject to compression, resizing, repeated sharing, and re-digitization. Such transformations can alter or suppress the visual artifacts on which detectors rely, substantially degrading the performance of models trained on clean and controlled datasets. Motivated by this issue, in this work we first perform a systematic zero-shot benchmark of six VLMs, evaluating different types of prompts, across three different acquisition condition: original, social-media transferred, and re-digitized images. Based on this analysis we propose LITE (Look at the Image and Trust the Expert), a condition-aware framework that first estimates the condition of the input image and then routes it to the corresponding condition-specific VLM expert. Evaluated on B-RRDataset, LITE achieves 0.967 accuracy and a 0.966 F1-score, surpassing state-of-the-art deepfake detectors trained under the same protocol. Furthermore, LITE achieves state-of-the-art performance on SID-Set and exhibits strong cross-dataset generalization on TrueFake, despite being trained exclusively on B-RRDataset. These results show that exploiting condition-specific specialization within lightweight VLMs provides an effective strategy for robust deepfake detection under realistic image degradations. We publicly release our code at https://github.com/ALCOR-Lab-DIAG/LITE.
