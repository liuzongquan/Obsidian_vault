---
title: "SAiFE-gym: Model-based Environments for Automated Market Making with Concentrated Liquidity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.17788"
tags: ["SAiFE-gym", "集中流动性", "做市仿真"]
---

# SAiFE-gym: Model-based Environments for Automated Market Making with Concentrated Liquidity

发布面向集中流动性恒定乘积市场的向量化仿真环境集合，支持强化学习动态做市策略研究。

[阅读原文](https://arxiv.org/abs/2609.17788)

## 内容

arXiv:2609.17788v2 Announce Type: replace-cross
Abstract: We present SAiFE\_gym, a Python module that provides a collection of simulation environments for studying trading problems in constant product markets (CPMs) with concentrated liquidity (CL). These markets give liquidity providers (LPs) granular control over how their capital is allocated and enable them to adjust their range of liquidity provision dynamically based on market conditions, which in turn determines how they earn fees. We decompose the microstructure of CPMs with CL into interactive components that allow researchers and practitioners to capture various economic settings. We employ a vectorized approach to optimize our environments, making them scalable for high-dimensional reinforcement learning (RL) workflows, suitable for learning dynamic liquidity provision strategies. We demonstrate the benefits of our environments by evaluating the performance of RL agents in CPMs with CL under various market conditions.
