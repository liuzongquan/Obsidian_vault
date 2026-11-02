---
title: "Dreams Are Cheaper Than Flights: Curated World-Model Data Improves Aerial Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41030"
tags: ["世界模型", "合成数据", "航拍检测"]
---

# Dreams Are Cheaper Than Flights: Curated World-Model Data Improves Aerial Detection

用70亿参数视频世界模型生成无人机航拍数据，与真实数据混训使mAP@50-95提升4.3%，成本从外业转向算力。

[阅读原文](https://arxiv.org/abs/2610.41030)

## 内容

arXiv:2610.41030v1 Announce Type: cross
Abstract: Robot perception is increasingly data driven, yet field data is slow, costly, and sometimes disruptive to collect. Video world models offer a cheaper source: seeded with real frames, they extend a recorded scene into new footage with the deployment's sensor, altitude, and environment. We ask whether such synthetic data matches the utility of real field data and whether detectors trained with it perform in the field. Seeding a 7B-parameter world model with wildlife drone video, we more than double the training set with curated frames. On held-out videos from the same drones, mAP@50--95 rises 4.3\% when these frames are added to real data and 10.3\% when they replace it, and up to 33.5\% on an urban benchmark. Although an expert rejects an estimated 87.5\% of generated clips, the data costs about \$1,100 of GPU time, against more than \$3,200 of field labor alone for a less useful real training set. Synthetic data thus shifts data costs from fieldwork to compute.
