---
title: "Mapping Slums from Satellite Imagery using Machine Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00453"
tags: ["贫民窟制图", "Sentinel-2", "卫星影像"]
---

# Mapping Slums from Satellite Imagery using Machine Learning

结合Sentinel-2多光谱分类、CNN特征聚类与随机森林构建全球贫民窟制图流程，精度区间0.53至0.97。

[阅读原文](https://arxiv.org/abs/2612.00453)

## 内容

arXiv:2612.00453v1 Announce Type: new
Abstract: Over a billion people live in slums, yet mapping them and keeping records current remains difficult, hindering service provision and tracking of Sustainable Development Goal 11.1. Census data are coarse and infrequently updated, while satellite-based approaches typically need costly high-resolution imagery restricting studies to small areas. This thesis advances a scalable pipeline for building an open global slum inventory using freely available medium-resolution satellite imagery and machine learning. First, using free Sentinel-2 imagery across Colombia, Sudan, and Nigeria, we combine multispectral classification and grey-level co-occurrence matrix feature extraction with canonical correlation forests, achieving accuracies between 0.73 and 0.97. Second, to address label scarcity, we propose an unsupervised pipeline combining convolutional neural network feature extraction with clustering. Tested on Sentinel-2 imagery in South Africa and India, this approach achieves accuracies of 0.53 to 0.61 without requiring ground-truth labels or visual inspection. Third, we introduce SlumMapVisionBR, the largest publicly available dataset for slum mapping, comprising 30-meter Landsat imagery across over 100 Brazilian municipalities, where random forest and convolutional neural networks achieve accuracies up to 0.90. Finally, we show that gridded population data such as WorldPop can estimate slum population at city scale: for metropolitan Sao Paulo, estimates are only 5.9% below census field survey values. All experimental code and datasets are publicly available to support global slum monitoring.
