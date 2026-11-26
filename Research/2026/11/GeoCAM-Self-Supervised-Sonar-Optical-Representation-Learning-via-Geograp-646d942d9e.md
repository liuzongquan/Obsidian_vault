---
title: "GeoCAM: Self-Supervised Sonar-Optical Representation Learning via Geographic Overlap Supervision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34218"
tags: ["声呐光学", "跨模态自监督", "地理重叠"]
---

# GeoCAM: Self-Supervised Sonar-Optical Representation Learning via Geographic Overlap Supervision

提出GeoCAM，用GPS足迹重叠作为软正样本监督学习声呐与光学图像共享嵌入。

[阅读原文](https://arxiv.org/abs/2611.34218)

## 内容

arXiv:2611.34218v1 Announce Type: cross
Abstract: Cross-modal self-supervised learning for paired side-scan sonar and underwater optical imagery is a promising direction for benthic habitat understanding, but it remains underexplored because existing methods do not fully exploit the one-to-many correspondences and geographic metadata available in real opti-acoustic surveys. This limits the ability to learn representations that are both semantically meaningful and geometrically consistent from abundant unlabeled marine data. To address this problem, we present GeoCAM, a geography-guided framework that learns a shared embedding space for sonar tiles and their associated optical views without semantic annotations. GeoCAM achieves its goal by combining three components: (i) a Set Attention Aggregator that adaptively summarizes multiple optical observations into a single tile-level representation; (ii) a geometry-weighted InfoNCE objective that converts GPS-derived footprint overlap into soft positive supervision; and (iii) an optional cross-modal masked reconstruction branch that encourages physically grounded cross-modal alignment. Experiments on the BenthiCat SSS-CAM dataset show that GeoCAM can be effectively exploited to learn which sonar and camera samples describe the same seabed patch, improving cross-modal retrieval and alignment over strong contrastive baselines. Code is available at https://github.com/FadiZidiDz/GeoCAM.
