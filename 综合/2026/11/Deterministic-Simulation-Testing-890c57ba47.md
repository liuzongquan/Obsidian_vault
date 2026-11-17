---
title: "Deterministic Simulation Testing"
source: "Martin Fowler"
category: "综合"
score: 65
published: "2026-11-17T22:33:00+08:00"
link: "https://martinfowler.com/articles/deterministic-simulation-testing.html"
tags: ["确定性仿真测试", "分布式系统", "Tickloom"]
---

# Deterministic Simulation Testing

Martin Fowler 站点介绍确定性仿真测试，用模拟时钟网络存储让分布式系统故障可复现。

[阅读原文](https://martinfowler.com/articles/deterministic-simulation-testing.html)

## 内容

Distributed systems are hard to test because partial failures overlap
with live traffic and the same fault can produce different execution traces
on different runs. **Unmesh Joshi** describes how
deterministic simulation testing addresses this by replacing real clocks,
networks, and storage with simulated components driven by a single-threaded
execution loop. This allows simulating both hard failures and routine
slowdowns—such as network and disk latency spikes—and more importantly
makes every execution reproducible. This article explains the technique
using a quorum key-value store as a running example, with code from
Tickloom, a Java implementation of the approach.

[more…](https://martinfowler.com/articles/deterministic-simulation-testing.html)
