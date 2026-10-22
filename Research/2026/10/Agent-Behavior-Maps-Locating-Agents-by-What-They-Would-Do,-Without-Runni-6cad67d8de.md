---
title: "Agent Behavior Maps: Locating Agents by What They Would Do, Without Running Them"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30014"
tags: ["Agent行为地图", "动作似然", "ALFWorld"]
---

# Agent Behavior Maps: Locating Agents by What They Would Do, Without Running Them

用共享参考轨迹上的中心化动作对数似然刻画LLM与运行框架组合，无需新环境rollout即可定位行为差异。

[阅读原文](https://arxiv.org/abs/2610.30014)

## 内容

arXiv:2610.30014v1 Announce Type: cross
Abstract: LLM agents with similar success rates can follow different action sequences. An Agent Behavior Map represents LLM-harness combinations using centered action log-likelihoods on shared reference trajectories, without requiring new environment rollouts from the target agent. We derive error bounds relating squared coordinate distances to trajectory KL under explicit assumptions, and across eight cross-scored models the distances track the directly measured trajectory KL in rank order. Across 100 LLMs and four environments, ALFWorld-based coordinates support performance prediction and identify behavioral similarities. In ALFWorld, these similarities persist after controlling for success rates and model size, including across model families. As an extension, harness-component displacements approximately compose, with accuracy varying across components and environments.
