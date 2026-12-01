---
title: "SupplyChain-JEPA: Pretraining a Predictive World Model for Supply Chain Operations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40608"
tags: ["供应链JEPA", "世界模型", "供应链"]
---

# SupplyChain-JEPA: Pretraining a Predictive World Model for Supply Chain Operations

提出SupplyChain-JEPA供应链预测世界模型，在需求恢复等三项决策上优于基线。

[阅读原文](https://arxiv.org/abs/2611.40608)

## 内容

arXiv:2611.40608v1 Announce Type: new
Abstract: Supply chain decisions depend on operating conditions that records show in part. Stockouts censor demand, tracking reports arrive late, and order logs record the plan that was executed. Within a specific application, recovering the missing information is costly, and logs do not contain the outcomes of actions that were not taken. Other processes and simulators often record what a specific application hides. Combining these sources calls for one model. We propose SupplyChain-JEPA, a predictive world model pretrained on operational datasets and simulators. A common record format, which uses concepts from operations management, stores each value with its observation status and the time it became available. Following the joint-embedding predictive architecture, the State component learns to predict withheld current and future information under masks that follow real information gaps. The Dynamics component learns from paired simulator branches how the state changes under a candidate order. We apply our trained SupplyChain-JEPA model to three decisions: demand recovery under stockouts, early ranking of shipment risk, and replenishment-plan choice. Pretraining excludes the data of these decisions. On each decision, our system performs better than a conventional baseline.
