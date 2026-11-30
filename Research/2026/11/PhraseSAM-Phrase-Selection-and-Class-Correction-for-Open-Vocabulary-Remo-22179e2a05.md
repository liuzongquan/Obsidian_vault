---
title: "PhraseSAM: Phrase Selection and Class Correction for Open-Vocabulary Remote Sensing Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36989"
tags: ["PhraseSAM", "开放词汇分割", "遥感"]
---

# PhraseSAM: Phrase Selection and Class Correction for Open-Vocabulary Remote Sensing Segmentation

PhraseSAM在冻结SAM 3上选择互补短语并校正类别冲突，在八个遥感数据集达到60.5%平均mIoU。

[阅读原文](https://arxiv.org/abs/2611.36989)

## 内容

arXiv:2611.36989v1 Announce Type: new
Abstract: Open-vocabulary semantic segmentation uses text phrases to flexibly specify categories of interest across diverse remote-sensing tasks. However, the same class can have very different appearances across remote-sensing scenes. A single phrase may therefore cover only part of the class. Although expanding the phrase set can improve coverage, some phrases repeat existing responses, while others may activate competing classes and alter pixel labels. Semantically similar classes can still compete for the same pixels after phrase selection. We propose PhraseSAM, a training-free framework built on frozen SAM 3 that selects complementary phrases and corrects class conflicts. A large language model directly generates foreground candidate phrases and a background phrase set from the full class list. Foreground phrases are selected for class support, separation from competing classes, and complementary coverage; the background phrase set remains fixed. PhraseSAM identifies competing classes from their mutual responses and uses calibration pixels to set thresholds for changing pixel labels between those classes. The selected phrase set and correction rules are fixed before inference, with at most one correction per pixel. Across eight remote-sensing datasets, PhraseSAM achieves 60.5% mean mIoU, compared with 54.2% for GLoP-SAM3.
