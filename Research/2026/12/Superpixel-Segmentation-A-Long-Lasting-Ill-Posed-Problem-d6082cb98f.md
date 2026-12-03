---
title: "Superpixel Segmentation: A Long-Lasting Ill-Posed Problem"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2411.06478"
tags: ["超像素分割", "病态问题", "SAM"]
---

# Superpixel Segmentation: A Long-Lasting Ill-Posed Problem

论证超像素分割因形状尺寸正则约束本质上是病态问题，指出现有评估缺陷，并展示SAM无需专门训练即可取得有竞争力结果。

[阅读原文](https://arxiv.org/abs/2411.06478)

## 内容

arXiv:2411.06478v3 Announce Type: replace
Abstract: For many years, image over-segmentation into superpixels has been essential to computer vision pipelines, by creating homogeneous and identifiable regions of similar sizes. Such constrained segmentation problem would require a clear definition and specific evaluation criteria. However, the validation framework for superpixel methods, typically viewed as standard object segmentation, has rarely been thoroughly studied. In this work, we first take a step back to show that superpixel segmentation is fundamentally an ill-posed problem, due to the implicit regularity constraint on the shape and size of superpixels. We also demonstrate through a novel comprehensive study that the literature suffers from only evaluating certain aspects, sometimes incorrectly and with inappropriate metrics. Concurrently, recent deep learning-based superpixel methods mainly focus on the object segmentation task at the expense of regularity. In this ill-posed context, we show that we can achieve competitive results using a recent architecture like the Segment Anything Model (SAM), without dedicated training for the superpixel segmentation task. This leads to rethinking superpixel segmentation and the necessary properties depending on the targeted downstream task.
