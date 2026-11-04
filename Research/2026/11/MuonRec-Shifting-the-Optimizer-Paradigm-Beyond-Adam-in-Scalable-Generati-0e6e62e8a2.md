---
title: "MuonRec: Shifting the Optimizer Paradigm Beyond Adam in Scalable Generative Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.00416"
tags: ["MuonRec", "Muon优化器", "推荐系统"]
---

# MuonRec: Shifting the Optimizer Paradigm Beyond Adam in Scalable Generative Recommendation

首次将Muon优化器引入推荐系统训练，收敛步数平均减少32.4%，NDCG@10平均提升12.6%。

[阅读原文](https://arxiv.org/abs/2603.00416)

## 内容

arXiv:2603.00416v2 Announce Type: replace-cross
Abstract: Recommender systems (RecSys) are increasingly emphasizing scaling, leveraging larger architectures and more interaction data to improve personalization. Yet, despite the optimizer's pivotal role in training, modern RecSys pipelines almost universally default to Adam/AdamW, with limited scrutiny of whether these choices are truly optimal for recommendation. In this work, we revisit optimizer design for scalable recommendation and introduce MuonRec, the first framework that brings the recently proposed Muon optimizer to RecSys training. Muon performs orthogonalized momentum updates for 2D weight matrices via Newton-Schulz iteration, promoting diverse update directions and improving optimization efficiency. We develop an open-source training recipe for recommendation models and evaluate it across both traditional sequential recommenders and modern generative recommenders. Extensive experiments demonstrate that MuonRec reduces converged training steps by an average of 32.4\% while simultaneously improving final ranking quality. Specifically, MuonRec yields consistent relative gains in NDCG@10, averaging 12.6\% across all settings, with particularly pronounced improvements in generative recommendation models. These results consistently outperform strong Adam/AdamW baselines, positioning Muon as a promising new optimizer standard for RecSys training. Our code is available.
