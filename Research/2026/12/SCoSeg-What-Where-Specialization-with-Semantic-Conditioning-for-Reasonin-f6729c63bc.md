---
title: "SCoSeg: What-Where Specialization with Semantic Conditioning for Reasoning Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.08867"
tags: ["SCoSeg", "推理分割", "提示学习"]
---

# SCoSeg: What-Where Specialization with Semantic Conditioning for Reasoning Segmentation

提出SCoSeg接口，学习目标身份文本提示与空间范围框提示并条件化粗框预测和ROI细化，SCoSeg-4B在八个RefCOCO分割上平均82.7 cIoU。

[阅读原文](https://arxiv.org/abs/2609.08867)

## 内容

arXiv:2609.08867v2 Announce Type: replace
Abstract: Reasoning segmentation requires a model to infer which object an instruction describes and to delineate its extent. Attributes and relations identify the target, while coordinates specify where its mask should be grounded. We present SCoSeg, an interface that learns a text prompt for target identity and a box prompt for spatial extent. The text prompt conditions both coarse box prediction and region-of-interest refinement. A mask decoder reads the resulting prompts together. SCoSeg-4B averages 82.7 cIoU across eight RefCOCO-family splits. On ReasonSeg validation, specialized prompt construction improves gIoU from 64.3 to 66.0 over a shared-context interface with the same foundations and training recipe. Substituting a same-category instance's semantic states affects box and mask quality most when the candidates occupy similar regions. Shifting the input coordinates with semantics fixed shows how the geometric path improves an initial box and partially corrects spatial errors.
