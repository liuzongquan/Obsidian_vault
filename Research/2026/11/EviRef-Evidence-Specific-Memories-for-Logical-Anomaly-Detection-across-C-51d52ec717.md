---
title: "EviRef: Evidence-Specific Memories for Logical Anomaly Detection across Capture Conditions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19172"
tags: ["EviRef", "逻辑异常检测", "免训练"]
---

# EviRef: Evidence-Specific Memories for Logical Anomaly Detection across Capture Conditions

EviRef为每类证据建立独立参考记忆，免训练实现跨拍摄条件的逻辑异常检测，VID-AD AUROC达92.1%。

[阅读原文](https://arxiv.org/abs/2611.19172)

## 内容

arXiv:2611.19172v1 Announce Type: new
Abstract: Logical anomalies arise when every component looks normal but their combination violates the scene rules. In practical inspection, these rules must hold under varying backgrounds, illumination, and imaging quality, with only a few dozen normal images per scene, whereas existing methods couple normality with appearance and merge different constraints into one reference. We model logical normality as decomposable constraints and propose EviRef, a training-free method that builds a separate reference memory for each family of evidence. Component prototypes built once per scene parse images under any capture condition into one label space, on which occupancy and relation constraints are verified. Semantic constraints are verified with whole-image embeddings independent of parsing, and additional evidence such as text is admitted through a task-level gate without modifying existing memories. On VID-AD, EviRef attains a mean image-level area under the receiver operating characteristic curve (AUROC) of 92.1% (88.9% with visual evidence alone), the highest among the compared methods under each of five capture conditions, with a standard deviation of 0.5. Even with memories built from only 20 normal images per task, it surpasses all compared methods that use 50 normal images per task.
