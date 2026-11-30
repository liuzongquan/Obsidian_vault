---
title: "MF-EDA: Joining Membership Functions to Adapt the Number of Distributions in Gaussian EDAs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30436"
tags: ["MF-EDA", "分布估计算法", "双漏斗问题"]
---

# MF-EDA: Joining Membership Functions to Adapt the Number of Distributions in Gaussian EDAs

提出用高斯隶属函数把选中个体分解为多个分布再复合的MF-EDA，在双漏斗测试中成功次数由852/1800提升至1726/1800。

[阅读原文](https://arxiv.org/abs/2611.30436)

## 内容

arXiv:2611.30436v2 Announce Type: replace-cross
Abstract: An estimation-of-distribution algorithm (EDA) estimates one distribution from the selected individuals, usually one Gaussian, peaked where most of them are. On a double funnel the wider funnel supplies most of them, and the deeper one, which holds the global optimum, is lost early. This paper estimates the distribution as a composition of several distributions: the selected individuals are decomposed by Gaussian membership functions, as in a neuro-fuzzy system, each membership function is joined to its own local distribution, and the distributions are composed again when new solutions are generated. In every generation MF-EDA searches the principal and two-means directions for two separated groups, opens one or two membership functions through a calibrated detector, joins each to a local full-covariance Gaussian and samples from the normalised union; the number of distributions, one or two, thus follows the data without fitness evaluations. A membership function has height one, so each funnel receives samples according to its width, not its head count; a two-region model shows how the head-count weights of a mixture compound the deeper funnel's early disadvantage and bounds its survival under the composition, which has a closed-form density. On held-out seeds and paired runs the component raises the successes of a rank-weighted Gaussian EDA from 852 to 1726 of 1800 on 36 double-funnel settings and, on the 50-dimensional Lunacek double funnel, from 0 to 49 of 50 (AMaLGaM: 0 to 49), with no loss on single-funnel functions and the BBOB suite. Composing the same membership functions with head-count weights loses runs; other head-count-free shares do as well as the union. Restarted CMA-ES needs fewer evaluations on smooth double funnels, the method stops helping when the global funnel is much narrower or with more than two funnels, and a generation takes 18 to 23 times longer to compute.
