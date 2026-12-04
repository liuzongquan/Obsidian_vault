---
title: "Online Active Testing: Adaptive Importance Sampling for Unbiased Risk Estimation in Data Streams"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05567"
tags: ["在线主动测试", "重要性采样", "风险估计"]
---

# Online Active Testing: Adaptive Importance Sampling for Unbiased Risk Estimation in Data Streams

提出OAT框架，用自适应重要性采样在流式数据中无偏估计风险，实际任务仅需约35%标签。

[阅读原文](https://arxiv.org/abs/2612.05567)

## 内容

arXiv:2612.05567v1 Announce Type: new
Abstract: We address the problem of evaluating machine learning models under a limited labelling budget in streaming environments, where data arrive sequentially. This setting is particularly critical for embedded and continuously deployed systems, such as autonomous driving or computer-aided diagnosis, where models must reliably assess their own performance online. We focus on a constrained online setting, where labelling decisions must be made immediately, and data cannot be stored. We introduce an online active testing (OAT) framework based on an adaptive importance sampling estimator that provides unbiased risk estimation for both regression and classification tasks. While importance sampling has been extensively studied in pool-based settings, we establish novel theoretical ground for the fully online setting, including deviation bounds and consistency guarantees. We derive an optimal sampling strategy in order to minimise the estimator's variance, which is driven by the expected second moment of the loss. This strategy is expressed for common loss functions, including mean squared error, mean absolute error, 0-1 loss, and log-loss, and analysed from a statistical perspective. We empirically demonstrate the effectiveness of OAT on synthetic benchmarks, deep learning tasks, and a real-world application involving the evaluation of machine learning models for molecular simulations, where data are generated sequentially and labels require expensive quantum chemistry computations, showing improved efficiency and reliable performance estimation under limited labelling budgets. In particular, on the real-world task, OAT requires only $\sim$35% of labels to match the accuracy of a na{\"i}ve uniform baseline, compared to $\sim$20% for an oracle method that has access to the labels.
