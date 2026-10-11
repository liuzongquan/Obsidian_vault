---
title: "Robust and Efficient Noisy-Label Time-Series Classification via Dynamic Time Warping Based Granular Ball Computing"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 70
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.11704"
tags: ["DTW-GBC", "时序分类", "标签噪声"]
---

# Robust and Efficient Noisy-Label Time-Series Classification via Dynamic Time Warping Based Granular Ball Computing

提出基于DTW的粒度球计算DTW-GBC，在对称标签噪声下缓解性能下降并大幅减少推理时的DTW比较次数。

[阅读原文](https://arxiv.org/abs/2608.11704)

## 内容

arXiv:2608.11704v2 Announce Type: replace-cross
Abstract: Dynamic Time Warping (DTW)-based Nearest-Neighbor (NN) classifiers are effective for time-series classification but are vulnerable to mislabeled training samples and require numerous DTW computations during inference. We propose DTW-based Granular Ball Computing (DTW-GBC), which organizes temporally similar training samples into granular balls and performs classification at the granule level. We further develop two granular-ball construction strategies for DTW-GBC. Experiments on four benchmark datasets with symmetric label noise show that the two DTW-GBC variants generally mitigate the performance degradation caused by label noise while requiring substantially fewer comparisons than DTW-based 1-NN during inference. These findings suggest that DTW-GBC provides a favorable balance between classification robustness and inference efficiency.
