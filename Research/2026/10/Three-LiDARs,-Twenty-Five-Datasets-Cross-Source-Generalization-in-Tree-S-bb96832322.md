---
title: "Three LiDARs, Twenty-Five Datasets: Cross-Source Generalization in Tree-Species Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22606"
tags: ["FOR-species20K", "树种识别", "LiDAR"]
---

# Three LiDARs, Twenty-Five Datasets: Cross-Source Generalization in Tree-Species Recognition

在FOR-species20K激光雷达树种识别上把隐藏测试准确率从79.5%提至85.0%，并指出该分数不等于跨来源泛化能力。

[阅读原文](https://arxiv.org/abs/2610.22606)

## 内容

arXiv:2610.22606v1 Announce Type: new
Abstract: FOR-species20K is the largest public LiDAR benchmark for tree-species classification, pooling 25 independently collected terrestrial, mobile, and airborne laser-scanning datasets across 33 species. We introduce a multi-resolution, multi-view ConvNeXtV2 model that improves official hidden-test accuracy from 79.5% to 85.0%, ranking first at the time of submission. We then examine what this score measures. Because the hidden test is species-balanced, its overall accuracy is more comparable to a macro metric than to accuracy under the public set's long-tailed distribution. Moreover, the official random split places every source dataset in both training and evaluation. A logistic probe recovers source identity from out-of-fold model probabilities with 69% accuracy, while geometric features identify the source above 90% within two widely shared species; 18 of the 33 species occur in only one source. Under a source-species-cell holdout, evaluated on 5,566 trees from eight eligible species that retain the same LiDAR-type training support in other sources, the unweighted species mean falls from 82% to 36%, and tree-weighted accuracy falls from 95% to 60%. Count-matched retraining and experiments with two alternative backbones indicate that this gap is not explained by reduced training support alone, while an external PureForest experiment shows a smaller but consistent grouped-split effect. These results establish the 85% leaderboard score as strong in-distribution performance, but not as an estimate of source-disjoint generalization, motivating balanced metrics and source-aware evaluation. The code is available at: https://github.com/JaeLee18/FOR20K-lidar-tree-species
