---
title: "Revisiting Autoregressive GCNs for Vehicle Routing Problems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02972"
tags: ["自回归GCN", "车辆路径", "非对称VRP"]
---

# Revisiting Autoregressive GCNs for Vehicle Routing Problems

提出AR-GCN架构仅62.8万参数训练3轮，非对称VRP上取得1.64%最优性差距。

[阅读原文](https://arxiv.org/abs/2612.02972)

## 内容

arXiv:2612.02972v1 Announce Type: cross
Abstract: Autoregressive (AR) Attention Models have become the dominant paradigm in neural solvers for vehicle routing problems (VRPs), while GCNs are almost exclusively paired with non-autoregressive (NAR) decoding and post-search algorithms. In this work, we revisit the role of decoding strategies and model properties in neural VRP solvers, and challenge the conventional pairing of NAR decoding with GCNs. We propose AR-GCN, an efficient and generalizable architecture for both Symmetric and Asymmetric VRPs (SVRPs and AVRPs). Extensive benchmarks across multiple tasks show that AR-GCN achieves advanced generalization performance, particularly on AVRPs (e.g., achieving an optimality gap of 1.64% on ATSP-1K and -5.29% on ACVRP-1K). In particular, AR-GCN requires only 0.628M learnable parameters and 3-epoch training, providing new insights into the design of AR solvers for general VRPs. Our code and data are publicly available at https://github.com/HamJewel/AR-GCN-VRP.
