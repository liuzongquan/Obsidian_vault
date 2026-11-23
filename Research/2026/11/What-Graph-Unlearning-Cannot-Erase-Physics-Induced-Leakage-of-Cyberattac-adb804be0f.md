---
title: "What Graph Unlearning Cannot Erase: Physics-Induced Leakage of Cyberattack Information in Electric Vehicle Charging Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.19566"
tags: ["图遗忘", "EV充电网络", "物理泄漏"]
---

# What Graph Unlearning Cannot Erase: Physics-Induced Leakage of Cyberattack Information in Electric Vehicle Charging Networks

研究EV充电网络攻击定位中的图遗忘，发现移除充电功率数据后，耦合电压仍会泄漏被遗忘EVCS的攻击信息。

[阅读原文](https://arxiv.org/abs/2606.19566)

## 内容

arXiv:2606.19566v2 Announce Type: replace-cross
Abstract: Electric vehicle charging stations (EVCSs) can expose distribution feeders to cyberattacks. While machine learning methods, including graph neural networks (GNNs), can localize which bus is compromised, significant challenges remain in data sharing and model training. For example, data-sharing agreements grant EVCS operators the right to withdraw their charging power for privacy or security reasons from a deployed model, yet retraining from scratch on every request would repeat the full-retraining (FR) cost. To address this, we study graph unlearning (GU) for EVCS cyberattack localization, formulated as a feature-level unlearning problem on a graph-level multi-label classification task. We benchmark fine-tuning (FT) against two GU baselines on the IEEE 34-bus, 123-bus, and 8500-node distribution networks across three GNN backbones and cumulative unlearning scenarios. Experiments show that a GNN unlearned or retrained without the withdrawn power still localizes cyberattacks at the forgotten EVCSs. This physics-induced leakage floor arises because a cyberattack on an EVCS also shifts the voltages of electrically coupled buses. The distribution system operator can thus promise an EVCS operator that the deployed GNN model no longer uses its charging power data, but the voltages still reveal cyberattacks at its EVCS.
