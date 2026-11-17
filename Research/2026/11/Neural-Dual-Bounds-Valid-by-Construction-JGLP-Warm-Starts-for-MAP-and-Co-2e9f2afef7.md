---
title: "Neural Dual Bounds: Valid-by-Construction JGLP Warm-Starts for MAP and Constrained MAP"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19218"
tags: ["Neural Dual Bounds", "MAP推断", "JGLP热启动"]
---

# Neural Dual Bounds: Valid-by-Construction JGLP Warm-Starts for MAP and Constrained MAP

提出无标定的神经对偶界框架，单次前向输出MAP上界，用于JGLP热启动可将对偶间隙缩小数个数量级。

[阅读原文](https://arxiv.org/abs/2611.19218)

## 内容

arXiv:2611.19218v1 Announce Type: cross
Abstract: We present Neural Dual Bounds, a calibration-free framework that produces deterministic upper bounds for MAP inference in probabilistic graphical models using a single neural-network forward pass. The framework trains a network to output the edge messages of a mini-bucket style upper bound on a given join-graph decomposition in a self-supervised manner by directly minimizing a smooth dual objective. The output of this network can be used at test time to warm-start a standard JGLP optimizer. Across diverse benchmarks, this warm start yields dual gaps that are orders of magnitude tighter than those from zero initialization, with the largest gains in the early-iteration regime. We also apply our framework for the constrained MAP (CMPE) task, where neural warm starts with test-time adaptation are comparable to the adaptive baseline on Bayesian networks and achieve the tightest dual gaps, by one to two orders of magnitude, on the grid and segmentation families.
