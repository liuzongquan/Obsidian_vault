---
title: "SREGym: A Live Benchmark for AI SRE Agents with High-Fidelity Failure Scenarios"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.07161"
tags: ["SREGym", "SRE Agent", "故障注入"]
---

# SREGym: A Live Benchmark for AI SRE Agents with High-Fidelity Failure Scenarios

发布面向AI运维智能体的高保真基准SREGym，含90个真实SRE问题，前沿智能体端到端表现差异达40%。

[阅读原文](https://arxiv.org/abs/2605.07161)

## 内容

arXiv:2605.07161v4 Announce Type: replace
Abstract: AI agents are increasingly used to diagnose and mitigate failures in production systems, known as agentic Site Reliability Engineering (SRE). Current SRE benchmarks are limited to oversimplistic SRE tasks and are unfortunately hard to extend due to bespoke designs. We present SREGym, a high-fidelity benchmark for SRE agents. SREGym exposes a live system environment built atop real-world cloud-native system stacks, where high-fidelity failure scenarios are simulated through fault injectors. SREGym models the complexity of production environments by simulating (1) a wide range of faults at different layers, (2) various ambient noises, and (3) diverse failure modes such as metastable failures and correlated failures. SREGym is architected as a modular, extensible framework that orchestrates fault and noise injectors across stacks. SREGym currently includes 90 realistic, challenging SRE problems. We use SREGym to evaluate frontier agents and show that their capabilities varies significantly in addressing different kinds of failures, with up to 40% differences in end-to-end results. SREGym is actively maintained as an open-source project and has been used by researchers and practitioners.
