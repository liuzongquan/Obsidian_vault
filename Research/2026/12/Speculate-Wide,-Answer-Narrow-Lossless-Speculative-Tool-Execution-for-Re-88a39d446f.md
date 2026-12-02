---
title: "Speculate Wide, Answer Narrow: Lossless Speculative Tool Execution for Reasoning Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00940"
tags: ["SWAN", "投机工具执行", "无损加速"]
---

# Speculate Wide, Answer Narrow: Lossless Speculative Tool Execution for Reasoning Agents

提出无损投机工具执行框架SWAN，通过宽结果覆盖窄调用，在SWE-bench Verified等任务上以Qwen3-8B隐藏85.7%串行工具时间。

[阅读原文](https://arxiv.org/abs/2612.00940)

## 内容

arXiv:2612.00940v1 Announce Type: new
Abstract: Reasoning agents alternate between reasoning and tool execution, but each tool call adds waiting time to the agent's critical path. Speculative tool execution reduces this latency by predicting and executing calls during reasoning. Existing methods require predictions to match the eventual calls exactly. Early predictions leave more time to hide tool latency but often miss the final arguments, while accurate predictions arrive too late to save much time. Our key insight is that a wider tool result can serve a narrower call exactly, even when the predicted arguments differ. We present Speculate Wide, Answer Narrow (SWAN), a lossless speculative tool-execution framework. SWAN combines early probing, budget-aware region widening, and cross-turn result pooling. It serves calls through provable containment, preserving serial-equivalent observations and guaranteeing dominance over exact-match speculation on the same probes. We evaluate SWAN on SWE-bench Verified, BIRD-Bigscale, and GAIA-Text-103 with Qwen3-8B and Qwen3-4B. With Qwen3-8B, SWAN hides 85.7%, 29.5%, and 67.2% of serial tool time, respectively, compared with 55.2%, 10.8%, and 37.5% for SPORK. Across both model sizes, SWAN hides 1.5-3.4 times as much tool time as SPORK. On SWE-bench Verified, it achieves 70% of the attainable end-to-end latency reduction.
