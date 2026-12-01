---
title: "GLED-Bench: A Unified Benchmark for Graph-Level Anomalous Event Detection on Dynamic Graphs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38087"
tags: ["GLED-Bench", "动态图", "异常事件检测"]
---

# GLED-Bench: A Unified Benchmark for Graph-Level Anomalous Event Detection on Dynamic Graphs

发布首个带原生逐步标签的动态图图级异常事件检测基准，含7个真实数据集与四类12个基线。

[阅读原文](https://arxiv.org/abs/2611.38087)

## 内容

arXiv:2611.38087v1 Announce Type: cross
Abstract: Graph-level anomalous event detection on dynamic graphs is the task of deciding, at each time step of a discrete-time dynamic graph (DTDG), whether the whole snapshot deviates from the routine dynamics of the sequence. The task serves applications from cybersecurity to disaster response, yet it lacks a dedicated benchmark. Existing temporal graph benchmarks target link and node property prediction, dynamic graph anomaly detection benchmarks score individual nodes or edges, and graph-level anomaly detection benchmarks remain static or rely on injected anomalies, so natively labeled event data and a common protocol for this task are missing. We present GLED-Bench, to our knowledge the first step-wise benchmark for the task on DTDGs with native per-step labels. It assembles seven real-world event datasets from four domains, a statistical rule that tags each dataset as stationary, drifting, or periodic by its event process, a causal evaluation protocol with temporal splits and validation-only model selection, and twelve baseline methods in four categories. The evaluation shows that no method or temporal-modeling choice dominates, as the best-performing method changes from dataset to dataset and the best-performing method category differs across regimes on the sequences studied. GLED-Bench provides a common ground for evaluating detectors of graph-level anomalous events.
