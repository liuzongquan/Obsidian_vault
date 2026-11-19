---
title: "Towards Reliable Scaling Laws for Tabular Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24214"
tags: ["TabPFNv2", "缩放定律", "表格基础模型"]
---

# Towards Reliable Scaling Laws for Tabular Foundation Models

研究TabPFNv2类表格基础模型的缩放律，指出需同时扩展合成预训练数据规模范围，仅拟合缩放律不足以可靠外推。

[阅读原文](https://arxiv.org/abs/2611.24214)

## 内容

arXiv:2611.24214v1 Announce Type: cross
Abstract: Scaling laws are widely used to predict foundation model performance and guide compute allocation. However, tabular foundation models (TFMs) differ from conventional foundation models in that they are pretrained on virtually unlimited synthetic data from configurable distributions, while ultimately being evaluated on real-world datasets. We investigate whether scaling laws for TabPFNv2-style models reliably extrapolate to larger compute budgets and generalize across evaluation settings. Our analysis reveals differences between synthetic and real-world scaling behavior and shows that accurately fitting a scaling law does not necessarily yield reliable prescriptions on unseen datasets. In particular, selecting configurations using too few evaluation datasets leads to systematically over-optimistic performance estimates. We further demonstrate that compute-optimal scaling requires expanding the range of synthetic pretraining dataset sizes alongside model size and training compute. Increasing the maximum numbers of rows and features sampled during pretraining improves performance and produces more predictable scaling trends. These insights guide the training of more efficient TabPFNv2-like models, using the open-source training pipeline of nanoTabPFN.
