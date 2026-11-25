---
title: "Online Monitoring Framework for Automotive Time Series Data using JEPA Embeddings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.09985"
tags: ["JEPA", "异常检测", "车载时序"]
---

# Online Monitoring Framework for Automotive Time Series Data using JEPA Embeddings

提出基于JEPA自监督嵌入的在线监控框架，无需异常标签即可在nuScenes上检测目标状态异常。

[阅读原文](https://arxiv.org/abs/2602.09985)

## 内容

arXiv:2602.09985v2 Announce Type: replace-cross
Abstract: As autonomous vehicles are rolled out, measures must be taken to ensure their safe operation. In order to supervise a system that is already in operation, monitoring frameworks are frequently employed. These run continuously online in the background, supervising the system status and recording anomalies. This work proposes an online monitoring framework to detect anomalies in object state representations. Thereby, a key challenge is creating a framework for anomaly detection without anomaly labels, which are usually unavailable for unknown anomalies. To address this issue, this work applies a self-supervised embedding method to translate object data into a latent representation space. For this, a JEPA-based self-supervised prediction task is constructed, allowing training without anomaly labels and the creation of rich object embeddings. The resulting expressive JEPA embeddings serve as input for established anomaly detection methods, in order to identify anomalies within object state representations. This framework is particularly useful for applications in real-world environments, where new or unknown anomalies may occur during operation for which there are no labels available. Experiments performed on the publicly available, real-world nuScenes dataset illustrate the framework's capabilities.
