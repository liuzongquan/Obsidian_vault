---
title: "Rethinking Time Series Tokenization from a Frequency Perspective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28997"
tags: ["TimeFT", "时序token化", "频域"]
---

# Rethinking Time Series Tokenization from a Frequency Perspective

发现时序token化引入频谱失真，提出免参数频域分词器TimeFT，可即插即用提升多任务表现。

[阅读原文](https://arxiv.org/abs/2610.28997)

## 内容

arXiv:2610.28997v2 Announce Type: replace-cross
Abstract: Tokenization that partitions time series into subsequences has become a foundational paradigm in modern time series modeling. However, we find that current tokenization strategies inherently introduce spectral distortions, forcing the learned representations to diverge from the true underlying patterns such as trend, periodicity, and seasonality, thereby impairing model performance. Through theoretical analysis from a frequency perspective, we derive the boundary conditions under which such distortions occur. To overcome this distortion, we propose TimeFT, a nearly distortion-free frequency-based tokenizer for time series data. TimeFT obtains tokens through frequency-domain partitioning, frequency shifting, and Nyquist sampling. The method is parameter-free, incurs negligible computational complexity, and can serve as a drop-in replacement for existing tokenizers. Our extensive experiments on diverse tasks such as forecasting, classification, and anomaly detection demonstrate that TimeFT consistently and significantly improves performance.
