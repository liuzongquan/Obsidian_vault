---
title: "A general extractor for coherent patterns across time-frequency measurements"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.20317"
tags: ["TokEye", "时频信号", "无参考提取"]
---

# A general extractor for coherent patterns across time-frequency measurements

提出TokEye，从异构时频测量中无参考提取相干结构并跨传感器迁移。

[阅读原文](https://arxiv.org/abs/2602.20317)

## 内容

arXiv:2602.20317v3 Announce Type: replace-cross
Abstract: Scientific discovery increasingly depends on finding meaningful patterns within volumes of sensor data too large for manual inspection. Existing time-frequency event extractors are often engineered or trained on manually labeled examples for each instrument, which can be laborious and difficult to adapt to new environments. To address this, we introduce TokEye, a reference-free method that learns a general criterion for coherent structure from heterogeneous fusion measurements. A model developed under this method, without retraining, can extract signals from various other fields including marine bioacoustics and wideband radar. It recovers 82.5\% of expert-annotated stellarator signals, detects 78\% of dolphin whistles, and identifies radar events with 81.5\% average precision across six benchmarks, while processing full experimental spectrograms in under one second on a GPU. This transfer across unrelated sensors and physical systems reveals common exploitable structure in time-frequency measurements and establishes a scalable foundation for automated scientific signal discovery.
