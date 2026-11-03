---
title: "Resolve, Clear, or Defer: Training-Free Active Prototype Triage for Ecological Detection Pipelines"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01466"
tags: ["主动原型筛选", "生态监测", "BioCLIP2"]
---

# Resolve, Clear, or Defer: Training-Free Active Prototype Triage for Ecological Detection Pipelines

论文提出免训练主动原型triage框架，用BioCLIP2与DINOv3分别提供前景与背景证据，平衡生态检测自动识别与人工复核负担。

[阅读原文](https://arxiv.org/abs/2611.01466)

## 内容

arXiv:2611.01466v1 Announce Type: new
Abstract: Ecological monitoring increasingly relies on camera traps and aerial surveys that generate large image collections. High-recall animal detectors can localize candidate animals at scale. However, they also produce many detections that still require expert review, including false positives, ambiguous cases, and animals difficult to identify at the species level. Since exhaustive review requires substantial effort, we propose training-free active prototype triage, where reviewed detections become reusable evidence to (1) Resolve supported foreground classes, (2) Clear likely background false positives, or (3) Defer insufficiently supported cases for expert review. Across camera-trap and aerial datasets, foreground recognition and false-positive rejection benefit from different pretrained representations: BioCLIP2 provides foreground evidence while DINOv3 provides background evidence, reducing erroneous foreground clearing while improving automatic foreground recovery. Deferring unsupported cases avoids the higher error rates caused by forced decisions. Compared with confidence-thresholded multiclass k-NN and uncertainty-sampling logistic regression, prototype triage improves foreground recovery while maintaining competitive or lower review burden. Acquisition goes beyond class discovery: even after classes are represented, prototype choice determines how reliably evidence propagates through the remaining detections. Our results suggest that once animal localization reaches high recall, the challenge shifts from finding animals to deciding which examples to review, how to reuse them, and when evidence does not support an automatic decision.
