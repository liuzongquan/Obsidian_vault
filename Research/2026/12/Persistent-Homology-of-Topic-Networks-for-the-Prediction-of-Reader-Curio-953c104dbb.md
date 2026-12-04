---
title: "Persistent Homology of Topic Networks for the Prediction of Reader Curiosity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.11095"
tags: ["持续同调", "主题网络", "读者好奇心"]
---

# Persistent Homology of Topic Networks for the Prediction of Reader Curiosity

用BERTopic与持续同调刻画文本语义网络拓扑，好奇心预测解释偏差从30%升至73%。

[阅读原文](https://arxiv.org/abs/2506.11095)

## 内容

arXiv:2506.11095v3 Announce Type: replace-cross
Abstract: Reader curiosity, the drive to seek information, is crucial for textual engagement, yet remains relatively underexplored in NLP. Building on Loewenstein's Information Gap Theory, we introduce a framework that models reader curiosity by quantifying semantic information gaps within a text's semantic structure. Our approach leverages BERTopic-inspired topic modeling and persistent homology to analyze the evolving topology (connected components, cycles, voids) of a dynamic semantic network derived from text segments, treating these features as proxies for information gaps. To empirically evaluate this pipeline, we collect reader curiosity ratings from participants (n = 49) as they read S. Collins's ''The Hunger Games'' novel. We then use the topological features from our pipeline as independent variables to predict these ratings, and experimentally show that they significantly improve curiosity prediction compared to a baseline model (73% vs. 30% explained deviance), validating our approach. This pipeline offers a new computational method for analyzing text structure and its relation to reader engagement.
