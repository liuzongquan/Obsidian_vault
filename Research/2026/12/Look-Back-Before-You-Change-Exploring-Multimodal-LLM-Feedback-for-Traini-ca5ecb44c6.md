---
title: "Look Back Before You Change: Exploring Multimodal LLM Feedback for Training-free Open-Vocabulary Change Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38701"
tags: ["LookBackOVCD", "变化检测", "MLLM反馈"]
---

# Look Back Before You Change: Exploring Multimodal LLM Feedback for Training-free Open-Vocabulary Change Detection

提出免训练开放词汇变化检测框架，用多模态大模型复核初始预测再跨时相比较，四个数据集优于同类方法。

[阅读原文](https://arxiv.org/abs/2611.38701)

## 内容

arXiv:2611.38701v1 Announce Type: new
Abstract: Open-vocabulary change detection (OVCD) localizes changes specified by natural language queries in bi temporal remote sensing imagery. However, visual simi larities between land-cover categories and cross-temporal appearance variations can cause foundation models to mis judge target category or mask coverage, leading to false positives or false negatives. We propose LookBackOVCD, a training-free OVCD framework that uses feedback from a multimodal large language model (MLLM) to correct ini tial predictions before temporal comparison. The MLLM reviews both original images and relevant local regions to reassess target predictions by examining object attributes, surrounding context, and mask coverage. The resulting feedback guides local corrections to semantic responses and prompts a segmentation model to generate or refine masks in each image. A shared evidence pool stores and reuses observations for reference in subsequent judgments. The updated predictions are then compared across dates to produce the change map. Experiments on LEVIR-CD, WHU-CD, SECOND, and SC-SCD demonstrate that Look BackOVCD outperforms existing training-free methods in both building and multi-class change detection.
