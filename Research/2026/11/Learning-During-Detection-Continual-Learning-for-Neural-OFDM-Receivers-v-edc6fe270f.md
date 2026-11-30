---
title: "Learning During Detection: Continual Learning for Neural OFDM Receivers via DMRS"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.20361"
tags: ["OFDM接收机", "持续学习", "DMRS"]
---

# Learning During Detection: Continual Learning for Neural OFDM Receivers via DMRS

提出利用DMRS的OFDM神经接收机在线持续学习框架，无数据资源开销跟踪信道变化。

[阅读原文](https://arxiv.org/abs/2602.20361)

## 内容

arXiv:2602.20361v2 Announce Type: replace-cross
Abstract: Deep neural networks (DNNs) have been increasingly explored for receiver design because they can handle complex environments without relying on explicit channel models. Nevertheless, because communication channels change rapidly, their distributions can shift over time, often making periodic retraining necessary. This paper proposes an online and continual learning framework for orthogonal frequency-division multiplexing (OFDM) neural receivers that directly detect the soft bits of received signals. In two of its three pilot designs, the framework consumes no data-carrying resource elements. Unlike conventional fine-tuning methods that rely on dedicated training intervals or full resource grids, our approach leverages existing demodulation reference signals (DMRS) to simultaneously enable signal demodulation and model adaptation. We introduce three pilot designs: fully randomized, hybrid, and additional pilots that flexibly support joint demodulation and learning. To accommodate these pilot designs, we develop two receiver architectures: (i) a parallel design that separates inference and fine-tuning for uninterrupted operation, and (ii) a forward-pass--reusing design that reduces computational complexity. We further show that the masked-pilot loss is an unbiased estimator of the full-grid loss, derive the optimal masking ratio and a condition under which the receiver tracks a drifting channel, and quantify the computational cost of both architectures. Simulation results show that the proposed method tracks both slow and fast variations in delay spread and user velocity without spectral overhead or service interruption, that its error decreases monotonically across repeated traversals of the same channel conditions, and that it remains stable where methods relying on decoder-derived labels diverge at low signal-to-noise ratio or high code rate.
