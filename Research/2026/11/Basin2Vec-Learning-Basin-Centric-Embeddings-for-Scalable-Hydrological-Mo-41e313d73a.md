---
title: "Basin2Vec: Learning Basin-Centric Embeddings for Scalable Hydrological Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05164"
tags: ["Basin2Vec", "水文建模", "自监督"]
---

# Basin2Vec: Learning Basin-Centric Embeddings for Scalable Hydrological Modeling

自监督学习流域表征，在未见流域上预测性能达最强基线中位数的3.5倍。

[阅读原文](https://arxiv.org/abs/2611.05164)

## 内容

arXiv:2611.05164v1 Announce Type: cross
Abstract: Reliable streamflow prediction across time and in ungauged basins requires representations that capture hydrologically relevant basin characteristics. Existing methods rely on either fixed handcrafted attributes or general-purpose Earth observation embeddings not tailored to basin structure. We introduce \textbf{Basin2Vec}, a self-supervised framework that learns compact basin representations from hydroclimatic and physiographic data without observed streamflow. Basin2Vec organizes representation learning around basin scale and relationships across space and time. Across multiple forecasting architectures, it consistently outperforms predefined attributes and general-purpose geospatial embeddings in temporal generalization and zero-shot spatial transfer. Basin2Vec provides average relative gains of up to 8.3% temporally and achieves 3.5x the median predictive performance of the strongest baselines on unseen basins. These results demonstrate the effectiveness of basin-centric pretraining for transferable hydrologic prediction. Code is available at https://github.com/Muhammad-Talha-MT/basin2vec
