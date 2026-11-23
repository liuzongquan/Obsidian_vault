---
title: "INCISE: Training-Free In-Context Segmentation of Surgical Videos"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26734"
tags: ["INCISE", "手术视频分割", "免训练"]
---

# INCISE: Training-Free In-Context Segmentation of Surgical Videos

提出免训练上下文分割框架，仅标注1.7%训练帧作参考，手术视频分割mIoU达67.2%，超最优微调方法9.2点。

[阅读原文](https://arxiv.org/abs/2611.26734)

## 内容

arXiv:2611.26734v1 Announce Type: cross
Abstract: Surgical video analysis requires video object segmentation (VOS), yet existing methods are commonly based on pretrained model fine-tuning using a large number of expert labels. In-context segmentation (ICS) offers the promise of bypassing this high cost by segmenting a target video using a few annotated references, which are the sole source of surgical knowledge for a frozen model. However, existing ICS methods tend to draw such references at random, which concentrate on a few views that dominate a surgical video and can miss other objects of interest (e.g., transient instruments and small structures). To address these challenges, we propose INCISE, a training-free ICS framework for surgical videos. INCISE selects unlabeled frames from multiple surgical videos that jointly cover the local appearances of a target video, and then segments the target video using these references. With only 1.7% of training frames selected and annotated as references and no target video frame labeled, INCISE obtains 67.2% mean mIoU and outperforms the best SOTA fine-tuned method by 9.2 points. We hope INCISE can help establish ICS as a practical alternative to fine-tuning in surgical video analysis and other domains with a costly labeling burden.
