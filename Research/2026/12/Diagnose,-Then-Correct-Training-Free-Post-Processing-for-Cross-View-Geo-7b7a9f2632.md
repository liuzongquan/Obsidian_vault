---
title: "Diagnose, Then Correct: Training-Free Post-Processing for Cross-View Geo-Localization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40191"
tags: ["GeoLIFT", "跨视角定位", "无训练后处理"]
---

# Diagnose, Then Correct: Training-Free Post-Processing for Cross-View Geo-Localization

提出GeoLIFT，用PCA白化、多视角平均和Sinkhorn后处理提升冻结编码器的跨视角定位召回。

[阅读原文](https://arxiv.org/abs/2611.40191)

## 内容

arXiv:2611.40191v1 Announce Type: new
Abstract: Cross-view geo-localization estimates location by matching drone images to satellite maps. We show that training-free post-processing recovers substantial retrieval accuracy from frozen, task-trained encoders. Guided by descriptor measurements, GeoLIFT uses the established corrections of principal component analysis whitening to reweight the feature metric, multi-view averaging to stabilize the query descriptor, and Sinkhorn normalization to rebalance gallery scores. Matched validation-selected single-image ablations with frozen Sample4Geo on University-1652 show that whitening and Sinkhorn jointly recover 150 matches that neither recovers alone. One setting selected using held-out SUES-200 training-location correspondences improves Recall@1 for single-image queries scored in batches by 5.3 to 12.1 percentage points over raw cosine retrieval across four altitudes, with whitening accounting for most of this SUES-200 single-image gain, and also improves University-1652 retrieval. In an exploratory comparison using 54 candidate views per known building, whitening and mean fusion on MobileGeo features achieve 97.57% Recall@1 versus 97.15% for its published information-based view selection and weighting, with independent-query scoring. Whitening also improves real-flight localization, and controlled building visits show that queries from previously visited locations can improve scoring of subsequent queries.
