---
title: "EvoWeb: A Benchmark for Coding Agents on Evolving Web Applications"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16402"
tags: ["EvoWeb", "编码Agent", "网页演化"]
---

# EvoWeb: A Benchmark for Coding Agents on Evolving Web Applications

提出EvoWeb基准，用32个Web应用上320个累积请求评估编码智能体的长期演化开发能力。

[阅读原文](https://arxiv.org/abs/2610.16402)

## 内容

arXiv:2610.16402v1 Announce Type: new
Abstract: Web application development often proceeds through successive requests that extend an existing implementation. Yet web-generation benchmarks primarily evaluate development toward fixed specifications. We introduce EvoWeb, a novel benchmark comprising 320 cumulative requests over 32 web applications, grounded in real-world product features and structured by functional dependency graphs. Agents iteratively modify a persistent codebase, while a multimodal web agent tests each intermediate application in a live browser, assessing newly requested functionality, cross-request integration, and previously requested functionality. To characterize reliability throughout development, we integrate trajectory performance across user-tolerance thresholds rather than impose a fixed stopping criterion. Experiments across open- and closed-source frontier models show that EvoWeb reveals clear performance differences between models, with cross-request integration emerging as a key challenge. Further analysis shows that later requests with deeper or more numerous dependencies are solved less accurately, while runtime errors become more frequent over successive requests. EvoWeb provides a testbed for evaluating and improving coding agents in long-horizon, multi-request development.
