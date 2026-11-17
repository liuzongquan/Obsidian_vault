---
title: "TRACK: Tool-Augmented Reasoning over Time Series for Fault Diagnosis in Power Management System"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21178"
tags: ["TRACK", "故障诊断", "时序"]
---

# TRACK: Tool-Augmented Reasoning over Time Series for Fault Diagnosis in Power Management System

TRACK结合时序编码器与小语言模型做端侧电源故障诊断，15类基准上类别准确率超95%。

[阅读原文](https://arxiv.org/abs/2611.21178)

## 内容

arXiv:2611.21178v1 Announce Type: cross
Abstract: Fault diagnosis in power management systems running multiple loads relies on experts manually inspecting current and voltage waveforms, which fails to scale across deployed units. We present TRACK, which pairs a time series encoder with a Small Language Model to produce structured, physics-grounded diagnostic reports, calling tools for exact, verifiable calculations. It operates on-device, keeping proprietary sensor data local and avoiding expensive API calls. We introduce a rubric-based framework that evaluates these reports by scoring structure, signal fidelity, physics reasoning, diagnosis, and actionability through per-criterion verdicts. On a 15-class multi-load simulated benchmark, TRACK achieves over 95% fault-category accuracy and generalizes to out-of-distribution faults, whereas the best encoder-probing baseline reaches only 58% accuracy.
