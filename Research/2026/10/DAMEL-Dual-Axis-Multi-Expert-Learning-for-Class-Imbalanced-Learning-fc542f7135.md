---
title: "DAMEL: Dual-Axis Multi-Expert Learning for Class-Imbalanced Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.30135"
tags: ["DAMEL", "类别不平衡", "多专家学习"]
---

# DAMEL: Dual-Axis Multi-Expert Learning for Class-Imbalanced Learning

提出DAMEL双轴多专家学习，沿表示与时间轴聚合专家，降低类别不平衡下的预测偏差和方差。

[阅读原文](https://arxiv.org/abs/2605.30135)

## 内容

arXiv:2605.30135v2 Announce Type: replace-cross
Abstract: Various algorithms have been proposed to address the challenges posed by class-imbalanced learning from real-world data with long-tailed distributions. While these algorithms reduce prediction bias through rebalancing techniques, they often introduce increased prediction variance as a trade-off. Several multi-expert learning algorithms aim to address this variance but involve complex procedures. We propose a new multi-expert learning algorithm, called the dual-axis multi-expert learning (DAMEL), which reduces both bias and variance of predictions by using multiple experts along both representation and time axes. Along the representation axis, DAMEL concatenates the representations of multiple experts and trains an auxiliary balanced classifier simultaneously with the concatenated representations. Along the time axis, DAMEL aggregates network weights across training epochs, employing these aggregated weights during testing. Experimental results demonstrate that DAMEL reduces both bias and variance of predictions, highlighting its effectiveness in class-imbalanced learning.
