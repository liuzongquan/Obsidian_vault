---
title: "Vision Transformers Need Separated Local and Global Information Processing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40443"
tags: ["ViT", "全局信息泄漏", "注意力汇"]
---

# Vision Transformers Need Separated Local and Global Information Processing

定位局部patch直接读取全局[CLS]信息是全局token与注意力汇成因，移除该路径可修复稠密任务性能。

[阅读原文](https://arxiv.org/abs/2611.40443)

## 内容

arXiv:2611.40443v1 Announce Type: cross
Abstract: Self-supervised vision transformers have become common foundation models for several applications. However, when trained at scale, these models suffer from degraded local feature representations, in which often uninformative image-background patches store global class information. While several interventions have been proposed to detect and alleviate this problem, the underlying mechanism responsible for the formation of these global tokens remains underexplored. In this work, we investigate the root cause of this information leakage from the global [CLS] token to local patch tokens. Our analysis identifies local patch tokens' direct readout of global [CLS] information through self-attention as one of the direct causes of this phenomenon. We show that direct [CLS] readout precedes the emergence of high-norm tokens and attention sinks. Preventing the readout can remarkably enhance the local feature quality of vision transformers. Simply removing the problematic pathway from corrupted pretrained models improves performance on several dense tasks, including object discovery and zero-shot segmentation. We show that it is possible to further clean corrupted pretrained models through (i) value-projection-matrix surgery using calibration images or (ii) fine-tuning vision transformers (ViTs) to minimize the long tail of patch-to-[CLS] attention without using registers. Our experiments show that restricting patch-to-[CLS] attention consistently repairs ViTs exhibiting global-information-sink behavior and improves their performance on dense downstream tasks.
