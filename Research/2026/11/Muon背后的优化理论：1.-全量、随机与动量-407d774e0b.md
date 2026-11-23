---
title: "Muon背后的优化理论：1. 全量、随机与动量"
source: "苏剑林 科学空间"
category: "Research"
score: 84
published: "2026-11-23T11:02:00+08:00"
link: "https://spaces.ac.cn/archives/12014"
tags: ["Muon优化器", "LMO", "收敛分析"]
---

# Muon背后的优化理论：1. 全量、随机与动量

苏剑林解读Muon优化器基于非欧几里得信赖域的分析路线，覆盖全量、随机与动量设定。

[阅读原文](https://spaces.ac.cn/archives/12014)

## 内容

关于优化器，我们可以找到很多经典的收敛结论，比如“[炼丹](https://kexue.fm/tag/%E7%82%BC%E4%B8%B9/)”系列文章介绍的基于凸假设和遗憾界的一系列结果。除此之外，还有很多从不同角度切入、基于不同假设的分析，这些假设有强有弱，所得结论适用范围也有所不同，如何平衡理论推导所需要的简洁性与实际训练时的复杂性，是这个领域最艰难的问题之一。

本系列文章围绕Muon优化器介绍另一条分析路线，主要内容是来自论文[《Understanding Gradient Orthogonalization for Deep Learning via Non-Euclidean Trust-Region Optimization》](https://arxiv.org/abs/2503.12645)的一系列分析方法和结论，并补充自己的一些思考。

## 背景介绍

这篇文章主要关注的是LMO（Linear Minimization Oracle）类优化器，它的特点是：先选定一种范数，再在单位球内寻找与梯度内积最大的方向，并沿该方向的反方向更新参数。SignSGD、Muon等优化器都可以纳入这个框架，区别在于参数类型和所选范数的不同。

[[...]](https://spaces.ac.cn/archives/12014 "Muon背后的优化理论：1. 全量、随机与动量")
