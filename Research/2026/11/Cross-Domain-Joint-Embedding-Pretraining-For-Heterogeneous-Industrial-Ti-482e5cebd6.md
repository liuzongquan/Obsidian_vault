---
title: "Cross-Domain Joint-Embedding Pretraining For Heterogeneous Industrial Time Series"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02489"
tags: ["JEPA-HITS", "工业时间序列", "自监督"]
---

# Cross-Domain Joint-Embedding Pretraining For Heterogeneous Industrial Time Series

提出工业异构时间序列的跨域联合嵌入预训练，留一域预训练显著降低RUL等回归RMSE。

[阅读原文](https://arxiv.org/abs/2611.02489)

## 内容

arXiv:2611.02489v1 Announce Type: cross
Abstract: Industrial predictive maintenance and manufacturing tasks frequently contain abundant sensor measurements, but with limited labeled data. We investigate cross-domain self-supervised pretraining using joint-embedding predictive architecture for heterogeneous industrial time series (JEPA-HITS), which learns one encoder from various domains such as battery, semiconductor chemical mechanical planarization (CMP), computer numerical control (CNC) machining, and bearing while preserving dataset-specific temporal scales. We evaluate representation reuse on regression and classification problems under reduced-label downstream training, and leave-one-domain-out (LODO) pretraining. Compared with the same architecture initialized randomly, LODO pretraining reduces RMSE from 10.72 to 7.95 on battery remaining useful life (RUL), 4.34 to 3.89 on CMP, and 13.53 to 11.72 on tool wear regression, while improving bearing fault diagnosis macro-F1 from 0.547 to 0.737. Overall results suggest that unlabeled time series measurements from heterogeneous industrial processes can provide reusable representations for downstream learning with limited labeled data.
