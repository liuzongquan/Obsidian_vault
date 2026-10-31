---
title: "The Real Cost of Context: Predicting Compute Time and Energy Consumption in LLM Prefill and Decode Phases"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39621"
tags: ["Prefill", "Decode", "能耗预测"]
---

# The Real Cost of Context: Predicting Compute Time and Energy Consumption in LLM Prefill and Decode Phases

系统测量LLM prefill与decode的计算时间和能耗，发现prefill随输入长度线性与二次缩放。

[阅读原文](https://arxiv.org/abs/2610.39621)

## 内容

arXiv:2610.39621v1 Announce Type: new
Abstract: The integration of Large Language Models (LLMs) into agentic architectures has substantially increased token consumption, raising concerns about their energy footprint. Yet, estimating the energy consumption of proprietary API-based models remains challenging, and existing approaches focus primarily on generated output tokens while overlooking the impact of the large input contexts characteristic of agentic workflows. To address this gap, we systematically profile compute time and energy consumption across a wide range of prefill (input) and decode (output) token lengths. Using generalized linear models, we show that decode compute time and energy scale linearly with output length, whereas prefill compute time and energy exhibit both linear and quadratic scaling with input length. These findings demonstrate that input context becomes a relevant factor for large-context workloads. Furthermore, we show that compute time serves as a reliable proxy for energy consumption when direct energy measurements are unavailable. Our mapping framework enables precise energy estimation and supports more sustainable deployment decisions for agentic AI.
