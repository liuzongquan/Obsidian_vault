---
title: "Trace-Aligned Diagnostics for Agentic AI Pipelines"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05659"
tags: ["轨迹诊断", "TRAIL基准", "故障定位"]
---

# Trace-Aligned Diagnostics for Agentic AI Pipelines

基于TRAIL基准实现span级轻量诊断模型定位智能体流程故障，GAIA上类别F1 0.48、定位准确率0.61，优于LLM基线。

[阅读原文](https://arxiv.org/abs/2612.05659)

## 内容

arXiv:2612.05659v1 Announce Type: new
Abstract: Agentic AI systems are increasingly deployed within complex pipelines, where failures often arise from interactions across reasoning steps, tool calls, and external environments. In such settings, understanding system behavior requires diagnostics grounded in execution traces rather than post-hoc, high-level explanations. To assess this requirement, we study trace-aligned diagnostics for monitoring and debugging agentic AI pipelines. Using the TRAIL benchmark, we implement a lightweight span-level model that identifies and localizes failures, and compare its performance to LLM-based baselines. Our results show that trace-aligned methods outperform LLM-based approaches (0.48 vs. 0.39 category F1 and 0.61 vs. 0.55 localization accuracy on GAIA) without suffering from context-length issues, highlighting the importance of execution-grounded analysis for trustworthy AI systems.
