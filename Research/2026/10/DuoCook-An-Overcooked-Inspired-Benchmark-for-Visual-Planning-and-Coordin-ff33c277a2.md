---
title: "DuoCook: An Overcooked-Inspired Benchmark for Visual Planning and Coordination"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31511"
tags: ["DuoCook", "视觉规划", "多智能体协调"]
---

# DuoCook: An Overcooked-Inspired Benchmark for Visual Planning and Coordination

推出受Overcooked启发的20张地图视觉规划协调基准，最强模型平均订单完成率仅26.2%。

[阅读原文](https://arxiv.org/abs/2610.31511)

## 内容

arXiv:2610.31511v1 Announce Type: new
Abstract: Coordinating two players in a cooking task requires a vision-language agent to track changing scene states, sequence recipe steps, and allocate shared resources under a time budget. We introduce an Overcooked-inspired benchmark for evaluating these capabilities in Unreal Engine environments constructed using coding agents. A single vision-language model controls both players from top-down visual observations, selecting high-level actions while the engine executes navigation. The benchmark contains 20 maps in five categories. These categories support evaluation of centralized coordination under equipment contention, changing terrain, and handoff dependencies. A prop legend and pot ingredient-count indicators provide explicit visual cues, while grid-based destinations support spatial grounding. The evaluation compares four VLMs on all 20 maps, measuring task score, order completion, delivery precision, action acceptance rate, and model API expenditure. A memory ablation on the same 20 maps examines the effect of a shared, self-authored notebook while retaining six-response action history in both conditions. The strongest evaluated model, \texttt{gpt-6-astra}, achieves 26.2\% mean order completion. Notebook memory has mixed score effects across models, with positive mean differences for Claude and Qwen and negative differences for GPT and Gemini.
