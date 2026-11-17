---
title: "Recognizing Events Is Not Enough: Why Streaming VLMs Struggle in Compositional Instruction Triggering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18743"
tags: ["TEMPI", "流式VLM", "组合指令"]
---

# Recognizing Events Is Not Enough: Why Streaming VLMs Struggle in Compositional Instruction Triggering

提出实时VLM智能体TEMPI与CoTriggerBench基准，组合指令级成功率44.4%，超最强基线15.6个点。

[阅读原文](https://arxiv.org/abs/2611.18743)

## 内容

arXiv:2611.18743v1 Announce Type: new
Abstract: Recognizing individual events does not guarantee correct execution of compositional instructions in streaming video. For example, given the request "Notify me when the pot boils after someone turns on the stove and leaves the kitchen", existing models may recognize the individual events yet notify too early or miss the intended moment, failing to track how their temporal conditions are satisfied over time. To evaluate this gap, we introduce CoTriggerBench, which composes annotated video events into temporally constrained instructions and verifies notification timing and silence through executable event plans and source-event replay. To address this challenge, we propose a real-time VLM agent, TEMPI. TEMPI decomposes instructions into atomic event queries and temporal constraints, and uses Scenario Memory to continuously maintain task progress as event evidence arrives, allowing earlier observations to support subsequent decisions beyond the detector's visual window. Even when no notification is required, relevant events continue to update the scenario state. On CoTriggerBench, TEMPI achieves 44.4% instruction-level success, outperforming the strongest closed-source and fine-tuned open-source VLM baselines by 15.6 (Qwen3.8-Omni-Flash-Realtime) and 18.1 (MOSS-VL-Realtime) percentage points, respectively. To support efficient on-device streaming inference, we further optimize the streaming inference pipeline by overlapping partial visual encoding and LLM prefix prefill with frame arrival. On an 8 GB RTX 5060, our optimized detector implementation achieves a 4.90$\times$ speedup.
