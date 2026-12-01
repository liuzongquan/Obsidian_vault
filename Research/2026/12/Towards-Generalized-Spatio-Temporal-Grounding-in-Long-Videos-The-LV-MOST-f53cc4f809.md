---
title: "Towards Generalized Spatio-Temporal Grounding in Long Videos: The LV-MOSTG-9K Benchmark and the LOMOST Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40873"
tags: ["LV-MOSTG-9K", "长视频", "时空定位"]
---

# Towards Generalized Spatio-Temporal Grounding in Long Videos: The LV-MOSTG-9K Benchmark and the LOMOST Model

构建LV-MOSTG-9K长视频时空定位基准，并提出由粗到细的LOMOST模型。

[阅读原文](https://arxiv.org/abs/2611.40873)

## 内容

arXiv:2611.40873v1 Announce Type: new
Abstract: Given a natural language expression and a video, spatio-temporal video grounding (STVG) aims to identify the temporal segments and spatial locations of the described objects. Existing benchmarks mostly focus on short videos or assume matching targets exist, leaving zero-target and multi-target scenarios in long videos underexplored. In these scenarios, existing methods still struggle with modeling target counts, achieving accurate spatio-temporal localization, and the high cost of dense video frame encoding. To address these challenges, we introduce generalized spatio-temporal grounding in long videos and construct the LV-MOSTG-9K benchmark. To our knowledge, it is the first STVG benchmark to jointly evaluate zero, single, and multiple target expressions in continuous 5-10-minute videos. It comprises 8,788 expressions across 2,369 clips spanning films, documentaries, daily life, and travel, with 4.42 million bounding boxes annotated at the original frame rate. To bridge global long-video understanding with fine-grained spatial localization, we propose LOMOST, a coarse-to-fine grounding framework. LOMOST first predicts the target interval and coarse anchor-frame boxes from sparsely sampled frames spanning the full video. Within the predicted interval, its Spatial Localization Calibrator combines Semantic Query Contextual Modeling and Feature Prior Consistency Modulation, integrating query-conditioned contextual evidence with cross-frame feature consistency priors to refine frame-level target boxes. We evaluate LOMOST on three STVG benchmarks and achieve state-of-the-art spatio-temporal grounding performance on BOSTVG and LV-MOSTG-9K. We will release the LOMOST code and the LV-MOSTG-9K dataset at https://github.com/chenhe-hehe/LOMOST.
