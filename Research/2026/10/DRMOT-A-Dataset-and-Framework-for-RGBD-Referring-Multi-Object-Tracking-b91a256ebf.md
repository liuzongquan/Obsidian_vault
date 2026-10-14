---
title: "DRMOT: A Dataset and Framework for RGBD Referring Multi-Object Tracking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.04692"
tags: ["DRMOT", "RGB-D跟踪", "DRSet数据集"]
---

# DRMOT: A Dataset and Framework for RGBD Referring Multi-Object Tracking

构建RGB-D指代多目标跟踪数据集DRSet并提出DRTrack框架，利用几何感知GRPO微调MLLM进行空间语义跟踪。

[阅读原文](https://arxiv.org/abs/2602.04692)

## 内容

arXiv:2602.04692v3 Announce Type: replace-cross
Abstract: Referring Multi-Object Tracking (RMOT) aims to track specific targets based on language descriptions, playing a vital role in interactive AI systems such as robotics and autonomous driving. However, existing RMOT methods rely exclusively on 2D RGB observations. Since similar 2D projections can correspond to different 3D configurations, the available observations may not uniquely determine the referred targets. This creates a fundamental mismatch between the task requirements and the available input. To advance research on the DRMOT task, we construct DRSet, a dataset tailored for the DRMOT task. DRSet comprises 2,076 referring expressions over 186 RGB-D source sequences. It features synchronized RGB images and depth maps paired with language descriptions, including explicit depth-dependent descriptions, to systematically evaluate spatial-semantic detection and tracking capabilities. Furthermore, we propose DRTrack, an MLLM-guided depth-referring tracking framework. DRTrack leverages a Geometric-Aware GRPO fine-tuned Multimodal Large Language Model (MLLM) to achieve precise spatial-semantic detection from joint L+RGB+D inputs, while incorporating explicit depth cues to enforce robust trajectory association. Extensive experiments on the DRSet dataset demonstrate the effectiveness of our framework. Our dataset and code will be available at https://github.com/chen-si-jia/DRMOT.
