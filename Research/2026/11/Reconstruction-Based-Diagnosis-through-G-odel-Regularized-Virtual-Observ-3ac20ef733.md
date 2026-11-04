---
title: "Reconstruction-Based Diagnosis through G\\\"odel-Regularized Virtual Observability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04487"
tags: ["虚拟传感器", "故障诊断", "哥德尔逻辑"]
---

# Reconstruction-Based Diagnosis through G\"odel-Regularized Virtual Observability

提出基于虚拟传感器与哥德尔逻辑正则化的重构故障诊断方法，在多个工业数据集评估。

[阅读原文](https://arxiv.org/abs/2611.04487)

## 内容

arXiv:2611.04487v1 Announce Type: new
Abstract: Not every component in a technical system can be equipped with sensors. Hence, when a fault occurs, available sensors often detect it only after its effects have propagated. This makes the isolation of faults difficult. We approach this problem by introducing virtual sensors. For each combination of component and fault type, we let external knowledge describe the fault-sensitive variables. We introduce a novel neural observer that is only trained on normal data. For fault isolation, it uses available sensor measurements where it is possible and reconstructs missing variables as virtual sensors to predict normal behavior. It detects deviations between current values and nominal predictions and computes local symptoms, which are then compared by onset time. The result is a set of root causes describing the faulty behavior. We use G\"odel logic to encode physical knowledge and guide training. We evaluate our approach on synthetic networks, the Tennessee Eastman Process, and datasets of two modular production plants.
