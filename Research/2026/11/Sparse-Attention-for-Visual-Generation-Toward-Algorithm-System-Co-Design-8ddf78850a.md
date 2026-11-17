---
title: "Sparse Attention for Visual Generation: Toward Algorithm-System Co-Design"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21029"
tags: ["稀疏注意力", "视觉生成", "算法系统协同"]
---

# Sparse Attention for Visual Generation: Toward Algorithm-System Co-Design

以4+1+3框架综述视觉生成稀疏注意力，串联算法设计与硬件系统实现并总结评测指标。

[阅读原文](https://arxiv.org/abs/2611.21029)

## 内容

arXiv:2611.21029v1 Announce Type: new
Abstract: Rapid advances in image and video generation have enabled high-fidelity synthesis at higher resolutions and longer durations, making the quadratic cost of dense self-attention a major bottleneck as visual token sequences grow. Sparse attention seeks to preserve generation quality at lower computational cost by retaining informative query-key interactions and omitting less consequential ones, with end-to-end gains depending on the cost of constructing sparse support and the efficiency with which the system maps the resulting workload to hardware. We survey sparse attention for visual generation through a 4+1+3 analytical framework that links algorithmic design to system implementation. The framework examines how static and dynamic methods use source information and the evidence derived from it to decide which interactions to retain and at what granularity, while accounting for the roles of reuse in reducing repeated computation and correction in compensating for omitted contributions. We relate these algorithmic choices to their implementation on hardware through the framework's three system dimensions of data organization, execution, and dataflow. We summarize common evaluation metrics and discuss open challenges and research directions, providing researchers and practitioners with a reference for the joint design of sparse attention algorithms and systems.
