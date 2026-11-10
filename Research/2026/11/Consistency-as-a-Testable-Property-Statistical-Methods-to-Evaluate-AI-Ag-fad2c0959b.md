---
title: "Consistency as a Testable Property: Statistical Methods to Evaluate AI Agent Reliability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.10516"
tags: ["U统计量", "轨迹一致性", "Agent可靠性"]
---

# Consistency as a Testable Property: Statistical Methods to Evaluate AI Agent Reliability

用U统计量与核方法量化Agent在语义保持扰动下的一致性，指出轨迹级指标比pass@1更具诊断敏感性。

[阅读原文](https://arxiv.org/abs/2605.10516)

## 内容

arXiv:2605.10516v2 Announce Type: replace
Abstract: This paper establishes a rigorous measurement science for AI agent reliability, providing a foundational framework for quantifying consistency under semantically preserving perturbations. By leveraging $U$-statistics for output-level reliability and kernel-based metrics for trajectory-level stability, we offer a principled approach to evaluating agents across diverse operating conditions. Our proposal highlights the important distinction between the core capability and execution robustness of an agent, showing that minor task-level variations can induce complete strategy breakdowns despite the agent possessing the requisite knowledge for the task. We validate our framework through extensive experiments on three agentic benchmarks, demonstrating that trajectory-level consistency metrics provide far greater diagnostic sensitivity than traditional pass@1 rates. By providing the mathematical tools to isolate where and why agents deviate, we enable the identification and rectification of architectural concerns that hinder the deployment of agents in high-stakes, real-world environments.
