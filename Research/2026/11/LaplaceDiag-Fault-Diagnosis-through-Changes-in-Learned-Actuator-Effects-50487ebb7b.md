---
title: "LaplaceDiag: Fault Diagnosis through Changes in Learned Actuator Effects"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03849"
tags: ["LaplaceDiag", "故障诊断", "执行器效应"]
---

# LaplaceDiag: Fault Diagnosis through Changes in Learned Actuator Effects

提出数据驱动方法LaplaceDiag，通过学习执行器效应变化定位故障设备。

[阅读原文](https://arxiv.org/abs/2611.03849)

## 内容

arXiv:2611.03849v1 Announce Type: new
Abstract: Identifying faulty components from sensor anomalies is difficult because fault effects can propagate through a plant and different faults can produce similar observations. Detailed component models and labeled fault examples may also be unavailable. We introduce LaplaceDiag, a data-driven method that uses changes in actuator effects to narrow the search for faulty equipment. Actuators act on specific devices and mechanisms, so their changed effects can provide clues to root causes. LaplaceDiag learns a healthy plant model with LaplaceNet, a neural network that operates in Laplace space. It separates nonlinear prediction based on measured history from an explicit matrix that describes how actuator values affect sensor values. Keeping the history predictor fixed allows current actuator effects to be estimated by linear regression without retraining the neural network. Comparison with a healthy reference accounts for estimation uncertainty and normal variation to detect changes and generate actuator-related diagnostic hypotheses. The method supports online and offline diagnosis, providing an intermediate step between anomaly detection and identifying faulty components. We successfully evaluate LaplaceDiag on two datasets.
