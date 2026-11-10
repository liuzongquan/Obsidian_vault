---
title: "Frequency-consistent synthesis and selective transfer for medical image analysis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10070"
tags: ["医学图像合成", "频率一致性", "特征迁移"]
---

# Frequency-consistent synthesis and selective transfer for medical image analysis

提出频率一致合成与选择性特征迁移框架，将医学图像合成与下游任务学习联动，在五个数据集评估。

[阅读原文](https://arxiv.org/abs/2611.10070)

## 内容

arXiv:2611.10070v1 Announce Type: cross
Abstract: Complementary imaging is not always available, and realistic synthesis does not necessarily improve downstream analysis. Here we introduce a training framework linking medical image synthesis to task learning through adaptive frequency consistency and selective feature transfer. Image-specific frequency constraints encourage consistency of structure and detail. Features are transferred only when a teacher using synthetic images achieves a lower task-error score than the student by a task-specific margin on a labelled training sample. Evaluations across five datasets show improved translation fidelity with three adversarial and diffusion-based translators trained without paired supervision, alongside gains in brain-tumour segmentation on tumour-containing slices and lesion centre-point detection. All 105 reported paired comparisons yielded point estimates favouring the proposed methods, including 36 external translation comparisons on post?treatment MRI without retraining. These findings support synthetic modalities as task-oriented complements to acquired scans when complementary imaging is unavailable.
