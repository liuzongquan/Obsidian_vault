---
title: "SegPFN: Training-Free In-Context Segmentation with Tabular Prior-Data Fitted Networks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32045"
tags: ["SegPFN", "上下文分割", "PFN"]
---

# SegPFN: Training-Free In-Context Segmentation with Tabular Prior-Data Fitted Networks

提出免训练SegPFN，将上下文分割转为表格分类，在11个数据集上平均mIoU提升4.7。

[阅读原文](https://arxiv.org/abs/2611.32045)

## 内容

arXiv:2611.32045v1 Announce Type: new
Abstract: In-context segmentation (ICS) uses one or a few annotated reference images to specify what to segment in a target image. Existing training-free ICS approaches typically rely on manually designed inference procedures, which may limit how flexibly reference information is combined. Learned in-context inference offers an adaptive alternative, but acquiring this capability through segmentation-specific training can compromise generalization to unseen domains. We therefore ask: can a pretrained in-context learner infer what to segment from annotated references without segmentation-specific training? We introduce SegPFN, a training-free framework that reformulates ICS as tabular classification over frozen visual features. A frozen tabular prior-data fitted network (PFN) uses labeled reference patches as context to classify patches in the target image. We comprehensively benchmark SegPFN against major existing ICS methods across 11 datasets spanning semantic, part, and personalized segmentation. SegPFN improves overall mean intersection-over-union (mIoU) by 4.7 points over the strongest overall baseline and achieves the highest average mIoU in four of five task-shot settings. Further analyses show that hard-negative reference patches improve fine-grained target discrimination, while joint conditioning enables SegPFN to use multiple references effectively. These results show that SegPFN offers a simple and effective paradigm for training-free in-context segmentation.
