---
title: "Delineate Anything Flow: Fast, Country-Level Field Boundary Detection from Any Source"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.13417"
tags: ["DelAnyFlow", "田块边界", "YOLOv11"]
---

# Delineate Anything Flow: Fast, Country-Level Field Boundary Detection from Any Source

提出DelAnyFlow大规模田块边界制图框架，5.4小时完成乌克兰60.3万平方公里测绘，IoU达0.971。

[阅读原文](https://arxiv.org/abs/2511.13417)

## 内容

arXiv:2511.13417v3 Announce Type: replace
Abstract: Accurate satellite data-based field boundary delineation is essential for land management and agricultural statistics, but integrating tile-level predictions into continuous large-area vector products introduces topological errors and computational challenges. We present Delineate Anything Flow (DelAnyFlow), a framework for scalable field instance mapping that integrates the YOLOv11-based DelAny model with structured post-processing, cross-tile instance unification, vectorization, and topology-consistent simplification. DelAny is trained on the Field Boundary Instance Segmentation-22M (FBIS-22M) dataset, containing 672,909 multi-resolution patches from 0.25 to 10 m and 22.9 million field instances. It achieves a mean average precision (mAP@0.5) of 0.720 and mAP@0.5:0.95 of 0.477, with substantially faster inference than the zero-shot segment anything model (SAM2). Component-level evaluation shows that cross-tile unification reduces seam-induced field fragmentation by a factor of 4-6, while anchor-guided simplification reduces separated neighbouring fields from about 20% to 0.2% at comparable geometric compression. Demonstrating operational scalability, DelAnyFlow mapped Ukraine's entire 603,000 km$^2$ territory in 5.4 hours on a single workstation. Quantitative comparisons with independent operational products show larger intersection over union (IoU) values and small-object recall (producer accuracy), particularly for fragmented agricultural landscapes; DelAnyFlow reaches an IoU of 0.971 and a small-object recall of 0.878, compared with 0.926 and 0.405 for the best operational product. The framework provides a reproducible pathway from tile-level GeoAI predictions to spatially continuous, topologically consistent field-boundary products at regional and national scales. Code, models, data, and national vectors are available at https://lavreniuk.github.io/Delineate-Anything/.
