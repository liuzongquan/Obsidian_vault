---
title: "Optimal any-angle path planning in static and dynamic environments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.00065"
tags: ["路径规划", "Zeta*", "任意角度"]
---

# Optimal any-angle path planning in static and dynamic environments

提出椭圆前向扩展与视场扫描技术，构建静态Zeta*与动态Zeta*-SIPP，较SOTA规划器加速一个数量级。

[阅读原文](https://arxiv.org/abs/2607.00065)

## 内容

arXiv:2607.00065v2 Announce Type: replace-cross
Abstract: Any-angle path planning extends traditional graph-based path planning by allowing movement between any pair of vertices, rather than being restricted by predefined edges. It can find straighter and shorter paths in continuous space with graphs, making it particularly suitable for navigation in open areas. Many any-angle path-planning algorithms have been proposed, but only a few can guarantee optimal solutions. To address this challenge, this article focuses on optimal any-angle path planning on grids and introduces two general techniques that accelerate computation while preserving optimality in both static and dynamic environments: 1) elliptical forward expansion, which leverages ellipse-based neighborhoods to restrict the search space, and 2) field of view, which replaces traditional line-of-sight methods to speed up visibility checks. To integrate these two techniques, inverted and forward scanning are introduced. Inverted scanning establishes visual connections from open nodes, whereas forward scanning initiates scans from closed nodes. Building on the proposed techniques, Zeta\* and Zeta\*-SIPP are developed for static and dynamic environments respectively. Zeta\*, when combined with forward scanning, is similar to the state-of-the-art algorithm Anya and attains comparable performance. Unlike Anya, Zeta\* can be readily extended to other settings. For example, Zeta\*-SIPP, which extends Zeta\* by integrating Safe Interval Path Planning (SIPP), can find time-optimal any-angle paths in dynamic environments. Benchmarking results show that Zeta\*-SIPP achieves more than an order-of-magnitude speedup over the state-of-the-art optimal planner TO-AA-SIPP when using either scanning method. Overall, this research identifies the key requirements for achieving optimal any-angle path planning and introduces a unified approach suitable for different environments.
