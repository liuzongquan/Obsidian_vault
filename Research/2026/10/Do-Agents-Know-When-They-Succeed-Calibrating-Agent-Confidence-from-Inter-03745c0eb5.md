---
title: "Do Agents Know When They Succeed? Calibrating Agent Confidence from Internal Representations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.09448"
tags: ["LTD", "动作表示探针", "置信度校准"]
---

# Do Agents Know When They Succeed? Calibrating Agent Confidence from Internal Representations

提出LTD与ARP从内部表示校准多轮智能体成功置信度，在Bash、SQL、Python上优于表面校准基线。

[阅读原文](https://arxiv.org/abs/2609.09448)

## 内容

arXiv:2609.09448v2 Announce Type: replace
Abstract: As agentic systems getting adopted rapidly in safety critical applications, it is vital to measure the confidence associated with the agentic actions. In comparison to the traditional machine learning systems, agentic workflows have complex failure modes with planning, tool invocation and dynamic environment interactions. In this paper, we investigate whether model's internal representations provide stronger signals of eventual task success in multi-turn agentic setups. We introduce two complementary methods: Latent Trajectory Dynamics (LTD), which summarizes changes in residual-stream representations across an interaction trajectory, and the Action Representation Probe (ARP), which predicts success from representations formed at action decisions. Across three interactive benchmarks (Bash, SQL, Python) and three model families (Qwen14B, Qwen7B, DeepSeek6.7B), our methods consistently outperform surface level generation and sequence-based calibration baselines providing a zero-overhead reliability monitor that requires neither prompt alterations nor multi-sample rollouts.
