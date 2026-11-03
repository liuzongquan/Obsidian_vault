---
title: "Multiscale Policy Optimization for Long-Horizon LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.35013"
tags: ["MPO", "信用分配", "长程Agent"]
---

# Multiscale Policy Optimization for Long-Horizon LLM Agents

提出多尺度策略优化MPO，用轮次级优势估计与重要性采样对齐信用分配，在搜索、工具调用、自动化任务上稳定超过RL基线。

[阅读原文](https://arxiv.org/abs/2610.35013)

## 内容

arXiv:2610.35013v2 Announce Type: replace
Abstract: Long-horizon LLM agents interact with their environments through complete assistant turns while generating each action token by token. We observe that critic values vary primarily across turns, motivating optimization anchored at turns with finer credit allocation among tokens. We propose Multiscale Policy Optimization (MPO), combining Multiscale Advantage Estimation (MAE) and turn-level importance sampling to align credit assignment and policy updates at the turn scale. Extensive experiments across search, tool-use, and automation tasks with 4B and 30B-A3B models demonstrate consistent gains over strong RL baselines.
