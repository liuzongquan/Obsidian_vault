---
title: "LEGION: Benchmarking Language Agents on Sparse-Signal Investigation Under Adversarial Noise"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11896"
tags: ["LEGION", "智能体基准", "对抗噪声"]
---

# LEGION: Benchmarking Language Agents on Sparse-Signal Investigation Under Adversarial Noise

LEGION用企业遥测模拟器与74个对抗场景评估调查智能体，五个架构召回0.82-0.88但精度仅0.61-0.72。

[阅读原文](https://arxiv.org/abs/2611.11896)

## 内容

arXiv:2611.11896v1 Announce Type: new
Abstract: Autonomous language-model agents are increasingly deployed on discovery-driven tasks where signal is sparse and most retrieved information is irrelevant. Current benchmarks fail to evaluate this regime due to dense signals, cooperative environments, and ground truth typically being only a few tool calls away. We introduce Legion, a benchmark framework coupling a stochastic enterprise-telemetry simulator (Legion-Sim) with a tiered library of 74 expertly-crafted adversarial scenarios (Legion-Bench) and an evaluation protocol that scores investigation efficiency alongside detection accuracy. Scenarios are injected into freshly simulated companies, allowing independent control over confounder density and event volume. We test five agent architectures on two simulated companies and find that while recall is high (0.82-0.88) precision lags behind (0.61--0.72). They fail to find all of the indicators of compromise of the attack or mistake genuine indicators with attack related ones, which is critical in the context of cybersecurity investigation. Failures are consistent across reasoning tiers and persist across confounder density and event volume. We release Legion, the scenario library, performance on common agent architectures, and pipeline for reproducibility and extension.
