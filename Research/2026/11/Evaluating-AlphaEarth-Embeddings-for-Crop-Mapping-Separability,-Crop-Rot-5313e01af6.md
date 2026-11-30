---
title: "Evaluating AlphaEarth Embeddings for Crop Mapping: Separability, Crop Rotations, and Cross-Continental Transferability"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.36857"
tags: ["AlphaEarth", "作物制图", "地理嵌入"]
---

# Evaluating AlphaEarth Embeddings for Crop Mapping: Separability, Crop Rotations, and Cross-Continental Transferability

评估AlphaEarth地理嵌入在作物制图中的可分性与跨洲迁移，发现区域内精度最高但无标签迁移弱于手工特征。

[阅读原文](https://arxiv.org/abs/2610.36857)

## 内容

arXiv:2610.36857v3 Announce Type: replace
Abstract: Earth observation (EO)-based crop mapping supports food security, a central aim of United Nations Sustainable Development Goal 2 (Zero Hunger), but it is unclear whether the learned vectors (embeddings) that geospatial foundation models provide for every location improve it across years and regions. We compared AlphaEarth embeddings (Google DeepMind) with compact engineered features (spectral, normalized difference vegetation index, NDVI, and harmonic; 4--6 features each) in five US counties (2017--2023) and on smallholder fields in India (rabi 2021). Each year's features were paired with the crop grown that year, and four classifiers were used. Embeddings separated look-alike crops by larger margins than the engineered features, even at matched dimensionality, and, with the combined set, were the most accurate on counties held out of training (mean Macro F1 0.82 vs. 0.37--0.45). They also achieved the highest separability of rotation classes, though the lead was small once crop identity was removed, and their class signatures remained stable in later years for the same fields. Transfer between continents showed a different pattern. In a zero-shot test with three shared crops, embeddings retained 16--28\% of their within-region accuracy, against 60--93\% for harmonic and NDVI features, and 50 labeled target fields per class used alone (Macro F1 0.64 and 0.97) did better than adding them to the source data (0.50 and 0.92). In these experiments, embeddings achieved the highest accuracy within a region, engineered features transferred better without local labels, and the evaluation design provides a structured way to select features for crop mapping.
