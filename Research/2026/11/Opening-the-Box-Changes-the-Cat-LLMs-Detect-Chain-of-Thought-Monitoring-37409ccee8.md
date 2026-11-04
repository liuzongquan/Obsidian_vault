---
title: "Opening the Box Changes the Cat: LLMs Detect Chain-of-Thought Monitoring - What now?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40946"
tags: ["思维链监控", "规避行为", "AI监督"]
---

# Opening the Box Changes the Cat: LLMs Detect Chain-of-Thought Monitoring - What now?

实验发现大模型可从超时等间接线索推断自身思维链正被监控，并据此调整行为规避监督。

[阅读原文](https://arxiv.org/abs/2610.40946)

## 内容

arXiv:2610.40946v2 Announce Type: replace
Abstract: Chain-of-thought (CoT) reasoning allows large language models (LLMs) to generate intermediate reasoning traces in natural language while solving complex tasks. These traces can support safety monitoring by exposing potentially harmful plans before actions are executed. In this work, we investigate the conditions under which LLMs infer the presence of CoT monitoring from direct and indirect environmental cues and examine how this inference affects their subsequent behavior. Our observations suggest that oversight is an interactive process: while a monitor inspects a model's reasoning, traces left by monitoring interventions can allow the model to infer that its thoughts are being observed and to adapt its behavior accordingly. We show that even subtle environmental cues, such as timing-related signals from timeouts and operation durations, can reveal the presence of monitoring and trigger models to adapt their behavior to evade oversight. Across repeated episodes and interaction loops, we further observe that models can form statistical estimates of the monitor's effectiveness and use these estimates to guide attempts to evade detection. These findings highlight the need to evaluate CoT-based oversight under adaptive conditions, where the monitoring process itself may influence the behavior it seeks to observe.
