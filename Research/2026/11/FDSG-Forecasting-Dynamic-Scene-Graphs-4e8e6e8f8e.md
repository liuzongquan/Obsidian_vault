---
title: "FDSG: Forecasting Dynamic Scene Graphs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.01487"
tags: ["FDSG", "动态场景图", "随机微分方程"]
---

# FDSG: Forecasting Dynamic Scene Graphs

FDSG用查询分解与神经随机微分方程预测未来帧实体标签、框与关系，并提出场景图预测任务。

[阅读原文](https://arxiv.org/abs/2506.01487)

## 内容

arXiv:2506.01487v3 Announce Type: replace
Abstract: Dynamic scene graph generation extends scene graph generation from images to videos by modeling entity relationships and their temporal evolution. However, existing methods either generate scene graphs from observed frames without explicitly modeling temporal dynamics or predict only relationships while assuming static entity labels and locations. These limitations hinder effective extrapolation of both entity and relationship dynamics, restricting video scene understanding. We propose Forecasting Dynamic Scene Graphs (FDSG), a novel framework that predicts future entity labels, bounding boxes, and relationships, for unobserved frames while also generating scene graphs for observed frames. Our scene graph forecast module leverages query decomposition and neural stochastic differential equations to model entity and relationship dynamics. A temporal aggregation module further refines predictions by integrating observed and forecasted information via cross-attention. To benchmark FDSG, we introduce Scene Graph Forecasting, a new task for full future scene graph prediction. Extensive experiments on Action Genome and VidOR show that FDSG outperforms state-of-the-art methods on dynamic scene graph generation, scene graph anticipation, and scene graph forecasting. Codes will be released upon publication.
