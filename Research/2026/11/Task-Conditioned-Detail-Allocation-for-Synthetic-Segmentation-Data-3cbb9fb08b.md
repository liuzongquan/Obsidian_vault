---
title: "Task-Conditioned Detail Allocation for Synthetic Segmentation Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28841"
tags: ["TCDA", "合成数据筛选", "分割"]
---

# Task-Conditioned Detail Allocation for Synthetic Segmentation Data

提出任务条件细节分配TCDA，用模糊前后类别响应变化筛选用合成分割图并指导局部修补。

[阅读原文](https://arxiv.org/abs/2611.28841)

## 内容

arXiv:2611.28841v1 Announce Type: new
Abstract: Synthetic images sharing a segmentation label can differ in their training value. We propose Task-Conditioned Detail Allocation (TCDA) to select useful candidates and locally edit some remaining images. We ask whether image details provide class-specific cues in the regions marked by the label. We train a small task reference on frozen image features from real training images. We compare its class responses before and after blurring each candidate, and score how well these response changes align with the labeled regions. This detail allocation score ranks candidates from the same source. Comparing their response--label alignment with that of the real source image also guides repair decisions and, in multiclass tasks, the choice of regions to edit. Selected candidates and accepted repairs are used for training with the original labels and the unchanged downstream segmenter. Experiments on camouflaged object detection, degraded salient object detection, and adverse-condition semantic segmentation show that our selection outperforms equally sized random and label-agreement subsets. Combining selection and repair improves over real-only training by up to 0.019 in $S\_\alpha$ on COD10K and 2.86 mIoU points on ACDC.
