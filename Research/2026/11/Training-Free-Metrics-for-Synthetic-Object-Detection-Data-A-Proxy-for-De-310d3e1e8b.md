---
title: "Training-Free Metrics for Synthetic Object Detection Data: A Proxy for Detector Performance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.19817"
tags: ["CCDM", "合成数据评估", "目标检测"]
---

# Training-Free Metrics for Synthetic Object Detection Data: A Proxy for Detector Performance

提出免训练指标CCDM，按下游检测mAP对候选合成训练集排序。

[阅读原文](https://arxiv.org/abs/2606.19817)

## 内容

arXiv:2606.19817v3 Announce Type: replace
Abstract: Synthetic images are increasingly used to augment scarce real data for object detection. However, not all synthetic sets help equally, and the only way to know a set's value is to train a detector on it, which is slow and demands dense annotation. We ask whether a training-free metric can instead rank candidate synthetic training sets by their downstream utility. We propose Conditional-Composition Domain Match (CCDM), which converts any feature-space distance into a composition-stratified comparison, matching candidate and target within metadata-defined strata without training a detector. On COCO and VisDrone-DET, the best CCDM variant ranks 20 and 19 candidate training sets in strong agreement with YOLOv8 mAP (Spearman $\rho$ = 0.98 and 0.96), outperforming FID, KID, and MMD. Furthermore, CCDM holds when reference metadata comes from detector pseudo-labels instead of ground truth.
