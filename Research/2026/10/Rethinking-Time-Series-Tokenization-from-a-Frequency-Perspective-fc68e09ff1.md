---
title: "Rethinking Time Series Tokenization from a Frequency Perspective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28997"
tags: ["TimeFT", "频域分词", "时间序列"]
---

# Rethinking Time Series Tokenization from a Frequency Perspective

从频域分析揭示现有时间序列分词引入频谱失真，提出无参数TimeFT分词器，在预测、分类、异常检测上稳定提升。

[阅读原文](https://arxiv.org/abs/2610.28997)

## 内容

arXiv:2610.28997v1 Announce Type: cross
Abstract: Tokenization that partitions time series into subsequences has become a foundational paradigm in modern time series modeling. However, we find that current tokenization strategies inherently introduce spectral distortions, forcing the learned representations to diverge from the true underlying patterns such as trend, periodicity, and seasonality, thereby impairing model performance. Through theoretical analysis from a frequency perspective, we derive the boundary conditions under which such distortions occur. To overcome this distortion, we propose TimeFT, a nearly distortion-free frequency-based tokenizer for time series data. TimeFT obtains tokens through frequency-domain partitioning, frequency shifting, and Nyquist sampling. The method is parameter-free, incurs negligible computational complexity, and can serve as a drop-in replacement for existing tokenizers. Our extensive experiments on diverse tasks such as forecasting, classification, and anomaly detection demonstrate that TimeFT consistently and significantly improves performance.
