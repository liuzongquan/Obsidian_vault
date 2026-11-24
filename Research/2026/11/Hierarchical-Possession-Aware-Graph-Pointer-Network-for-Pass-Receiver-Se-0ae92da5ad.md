---
title: "Hierarchical Possession-Aware Graph Pointer Network for Pass Receiver Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.04803"
tags: ["HPGPN", "传球选择", "图指针网络"]
---

# Hierarchical Possession-Aware Graph Pointer Network for Pass Receiver Selection

提出层次化控球感知图指针网络HPGPN，在部分可观测的转播冻结帧设定下预测足球传球接球者。

[阅读原文](https://arxiv.org/abs/2609.04803)

## 内容

arXiv:2609.04803v2 Announce Type: replace
Abstract: Pass receiver selection is a fundamental task in football analytics, aiming to predict the intended receiver under a given game state. This task is challenging with event-centered freeze-frame observations, a broadcast-like setting that provides only partial and variable player visibility without complete trajectories or stable player identities. The model must therefore reason over anonymous visible candidates, opponent pressure, and recent context under partial observation. To address this setting, we propose a Hierarchical Possession-aware Graph Pointer Network (HPGPN), which formulates pass receiver selection as variable-size candidate prediction over visible teammates. HPGPN jointly models current player interactions, local event context, and possession-level temporal dynamics. It represents the current pass situation with a graph, incorporates fixed event context, and uses dynamic possession history to capture how the attacking sequence evolves. Candidate representations are refined hierarchically by integrating spatial, contextual, and historical evidence, and a glimpse pointer head scores the receiver candidates. Experiments on public football event and freeze-frame data show that HPGPN improves pass receiver selection performance. Ablation studies demonstrate the effectiveness of graph-based interaction modeling, fixed event context, and dual-branch dynamic possession-history modeling.
