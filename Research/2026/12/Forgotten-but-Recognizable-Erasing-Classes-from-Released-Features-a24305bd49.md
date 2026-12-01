---
title: "Forgotten but Recognizable: Erasing Classes from Released Features"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39710"
tags: ["ERASE", "类遗忘", "特征擦除"]
---

# Forgotten but Recognizable: Erasing Classes from Released Features

提出ERASE利用冻结模型自知识预测剩余类位置，用高斯最优传输移动遗忘类特征，使新分类器难以识别遗忘类。

[阅读原文](https://arxiv.org/abs/2611.39710)

## 内容

arXiv:2611.39710v1 Announce Type: new
Abstract: Class unlearning removes a set of classes from a trained model, with retraining on the remaining classes as the reference. When features are released, a linear probe trained on them still recognizes the forget classes in retrained models, more so for more accurate models. This implies that deleting the data of a class does not delete the class from the features. An accurate model already knows where the features of its remaining classes lie. ERAsure by SElf Knowledge (ERASE) therefore predicts the location and shape of each remaining class from the frozen model, without remaining-class samples, and moves each forget class onto them by Gaussian optimal transport. ERASE with class Moments (ERASE-M) instead takes them from moments stored for every class before deletion, which also keeps detectors near chance. Across classification, segmentation, and detection with diverse networks and backbones, new classifiers rarely recognize the forget classes, and both methods outperform baselines on most benchmarks.
