---
title: "DexDICE: Reconciling Safety and Performance via Dual-Expert Offline Imitation Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09433"
tags: ["DexDICE", "双专家模仿", "安全约束"]
---

# DexDICE: Reconciling Safety and Performance via Dual-Expert Offline Imitation Learning

提出DexDICE双专家离线模仿学习，结合安全示范与高性能示范，并在实机导航验证。

[阅读原文](https://arxiv.org/abs/2611.09433)

## 内容

arXiv:2611.09433v1 Announce Type: cross
Abstract: Ensuring high returns while providing strong safety guarantees in offline imitation learning (IL) is a fundamental challenge: existing approaches either rely on explicitly specified cost functions, which are difficult to design for complex real-world safety constraints, or require expert demonstrations that are both safe and high-performing, which are often too costly to collect. We introduce dual-expert imitation learning, which leverages two complementary data sources: (i) safety-compliant demonstrations that faithfully follow safety guidelines but may be suboptimal, and (ii) performance-oriented demonstrations that achieve high returns but may violate safety guidelines. To address this problem, we propose DexDICE (Dual-expert offline imitation learning via stationary DIstribution Correction Estimation). Instead of conventional distribution constraints, DexDICE combines DICE-style offline learning with safe support constraints, enabling agents to exploit high-return behaviors while remaining within safety-compliant regions. We prove that the ideal solution satisfying this constraint exactly has zero unsafe-region visitation with high probability. We evaluate DexDICE on a re-curated DSRL benchmark and validate it on a real-world mobile-robot navigation task trained directly from human teleoperation demonstrations, where it substantially outperforms baselines and remains robust to data scarcity and quality degradation.
