---
title: "WoodBR-Cross: A public wood-image dataset and individual-tree-disjoint benchmark for species identification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.12676"
tags: ["木材识别", "数据集", "分组评测"]
---

# WoodBR-Cross: A public wood-image dataset and individual-tree-disjoint benchmark for species identification

发布WoodBR-Cross木材横截面图像数据集，采用按树划分的防泄漏评测。

[阅读原文](https://arxiv.org/abs/2610.12676)

## 内容

arXiv:2610.12676v2 Announce Type: replace
Abstract: Wood identification supports timber inspection and species conservation. However, benchmarks can overestimate generalization when photographs of the same tree occur in training and test sets. We present WoodBR-Cross: 4,875 transverse-surface microscope images, 38 operational taxonomic classes and 303 catalogue-linked trees. A species subset contains 3,406 images, 20 classes and 214 trees. Task A evaluates all classes using duplicate-aware image partitions. B1 partitions images of the species subset, allowing different photographs of one tree across partitions. B2 keeps each tree's photographs together, testing recognition of unseen trees on the same subset. We benchmark three backbones and baselines across three folds and five training seeds. Validation-selected ConvNeXt-Tiny achieves B2 tree-level macro-F1 of 0.8621 +/- 0.0317; frozen DINOv2 features yield 0.9000 +/- 0.0722. Values are means +/- SD across three folds; fine-tuned scores are seed-averaged within folds. This resource supports reproducible, group-aware evaluation.
