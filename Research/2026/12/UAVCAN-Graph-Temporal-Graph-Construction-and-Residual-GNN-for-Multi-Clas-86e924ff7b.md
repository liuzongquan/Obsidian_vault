---
title: "UAVCAN-Graph: Temporal Graph Construction and Residual GNN for Multi-Class Attack Detection in UAV Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37963"
tags: ["UAVCAN", "入侵检测", "图神经网络"]
---

# UAVCAN-Graph: Temporal Graph Construction and Residual GNN for Multi-Class Attack Detection in UAV Systems

提出UAVCAN-Graph图神经网络入侵检测框架，在UAVCAN攻击数据集上宏平均ROC-AUC达0.9954。

[阅读原文](https://arxiv.org/abs/2611.37963)

## 内容

arXiv:2611.37963v1 Announce Type: cross
Abstract: Unmanned Aerial Vehicles (UAVs) rely on Controller Area Network (CAN) bus communication governed by the UAVCAN protocol for real-time data exchange between onboard components. This commu nication channel remains vulnerable to cyber attacks including flood ing, fuzzy injection and replay attacks. Existing intrusion detection ap proaches predominantly employ binary classification that fails to distin guish among specific attack types. In this paper we propose UAVCAN GRAPH, a graph-based intrusion detection framework that transforms temporal CAN bus traffic into communication graphs using a sliding win dow approach. Each graph encodes node-level features derived from inter arrival time statistics, payload entropy, UAVCAN transfer ID continuity and PageRank centrality. A Residual GraphSAGE architecture with skip connections processes these graphs through four message-passing layers followed by dual pooling for graph-level classification into four classes: Normal, Flooding, Fuzzy and Replay. We employ Focal Loss to handle class imbalance and augment underrepresented attack categories through dense temporal windowing. Evaluation on the HCRL UAVCAN Attack Dataset comprising 10 attack scenarios demonstrates that UAVCAN GRAPH achieves a macro-averaged ROC-AUC of 0.9954 with strong separation across all four attack categories. The t-SNE visualization of learned graph embeddings confirms distinct clustering of attack types in the latent space.
