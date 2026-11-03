---
title: "Sub-Band Spectral Matching with Localized Score Aggregation for Robust Anomalous Sound Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.13749"
tags: ["BEAM", "异常声音检测", "DCASE"]
---

# Sub-Band Spectral Matching with Localized Score Aggregation for Robust Anomalous Sound Detection

提出按子带检索邻居并均匀聚合打分的BEAM，无需任务特定训练即在DCASE Task2上表现强劲且抗噪。

[阅读原文](https://arxiv.org/abs/2603.13749)

## 内容

arXiv:2603.13749v2 Announce Type: replace-cross
Abstract: Detecting subtle deviations in noisy acoustic environments is central to anomalous sound detection (ASD). A common training-free ASD pipeline temporally pools frame-level representations into a band-preserving feature vector and scores anomalies using a single nearest-neighbor match. However, this global matching can inflate normal-score variance through two effects. First, when normal sounds exhibit band-wise variability, a single global neighbor forces all bands to share the same reference, increasing band-level mismatch. Second, cosine-based matching is energy-coupled, allowing a few high-energy bands to dominate score computation under normal energy fluctuations and further increase variance. We propose BEAM, which stores temporally pooled sub-band vectors in a memory bank, retrieves neighbors per sub-band, and uniformly aggregates scores to reduce normal-score variability and improve discriminability. We further introduce a parameter-free adaptive fusion to better handle diverse temporal dynamics in sub-band responses. Experiments on multiple DCASE Task 2 benchmarks show strong performance without task-specific training, robustness to noise and domain shifts, and complementary gains when combined with encoder fine-tuning.
