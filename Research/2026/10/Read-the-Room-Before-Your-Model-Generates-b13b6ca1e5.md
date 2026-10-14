---
title: "Read the Room Before Your Model Generates"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18820"
tags: ["温度采样", "场景嵌入", "解码"]
---

# Read the Room Before Your Model Generates

提出Scenario-Actor温度选择框架，从Transformer隐状态提取场景结构并从场景嵌入推断解码温度，在Llama-3.1-8B上提升目标完成与开放式指令跟随。

[阅读原文](https://arxiv.org/abs/2610.18820)

## 内容

arXiv:2610.18820v1 Announce Type: new
Abstract: Large language models (LLMs) generally rely on sampling temperature to regulate the amount of randomness in their outputs. Mainstream methods for selecting temperature typically involve fixed, heuristic global settings and context or token-level calibration, rather than a geometrically interpretable representation of the communicative scenario. In this work, we introduce a simple and interpretable temperature selection framework, the \textbf{Scenario-Actor}, which adapts decoding to the inferred situational characteristics. Scenario-Actor extracts scenario-relevant structures from Transformer hidden states and determines the temperature from scenario embedding, a structured geometric representation of the communicative setting. Empirical results show that on Llama-3.1-8B-Instruct, Scenario-Actor achieves strong goal-completion performance in interactive social scenarios, significant gains on open-ended instruction following, and competitive performance on multi-turn conversation compared to multiple baselines.
