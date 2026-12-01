---
title: "To Add or Not to Add: Training-Free Contribution Prediction of New Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39528"
tags: ["ADEM", "数据贡献预测", "免训练"]
---

# To Add or Not to Add: Training-Free Contribution Prediction of New Images

提出免训练ADEM从任务相关性、标签正确性和唯一性预测新增图像对测试性能的影响，46个任务上均最优。

[阅读原文](https://arxiv.org/abs/2611.39528)

## 内容

arXiv:2611.39528v1 Announce Type: new
Abstract: Vision models rely on the volume and variety of training data, which can be expanded with further data collection and labeling new images or by generating synthetic ones. Adding data is not always beneficial and irrelevant, mislabeled or redundant images can degrade performance, so candidate data should be assessed before use. However, existing data quality metrics are not designed for this setting as they ignore labels, reward redundancy, or require training.
We introduce the Anticipated Downstream Effect Metric (ADEM), a training-free score that predicts how adding a candidate image set to a trusted training set will change test performance. ADEM scores each candidate image on task relevance, label correctness and uniqueness and then combines these three image-level properties into a single set-level score.
We compare ADEM with 20 existing metrics on 1151 candidate sets from 46 image classification, semantic segmentation and object detection tasks, measuring the gain of each set by training. ADEM ranks the candidate sets with a mean Spearman correlation of 0.85 with measured gain, compared with 0.63 for the strongest baseline, and is the best performing metric on all 46 tasks. Project page is available \href{https://caglarmert.github.io/ADEM.html}{here} and code \href{https://github.com/caglarmert/ADEM}{here}.
