---
title: "SlicePlanner: Logic-Guided Agentic AI for Online QoS-Aware Network Slicing in Open RAN"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33664"
tags: ["SlicePlanner", "网络切片", "O-RAN"]
---

# SlicePlanner: Logic-Guided Agentic AI for Online QoS-Aware Network Slicing in Open RAN

提出逻辑引导的闭环切片框架，实测较静态切片降低86%、较DRL切片降低50%的SLA时延违规，且无需在线重训练。

[阅读原文](https://arxiv.org/abs/2611.33664)

## 内容

arXiv:2611.33664v1 Announce Type: new
Abstract: Adaptive network slicing in Open Radio Access Network (O-RAN) demands reconfiguration decisions that respond to live traffic conditions while remaining safe with respect to Service Level Agreement (SLA) constraints, a combination that purely data-driven controllers cannot reliably guarantee without continuous retraining. We present SlicePlanner, a logic-guided closed-loop framework that treats each RAN reconfiguration as a controlled hypothesis: proposed from live and historical KeyPerformance Indicator (KPI) evidence, filtered through explicit SLA constraints and mined RAN control rules, and committed only when post-action measurements confirm improvement. SlicePlanner comprises two cooperating agents: SliceSense, which monitors live KPIs, retrieves context-conditioned evidence, and ranks candidate RAN actions through a surrogate-guided admissibility filter; and SliceGuard, which validates post-action KPI responses, rolls back harmful configurations, and refreshes rules under distribution drift. Validated over the air using OpenAirInterface, FlexRIC, and commercial Sierra Wireless 5G devices, SlicePlanner reduces SLA latency violations by up to 86% over static slicing and 50% over Deep Reinforcement Learning (DRL)-based slicing, while maintaining comparable cell throughput and auditable decisions without online retraining.
